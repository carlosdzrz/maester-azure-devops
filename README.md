# Maester 3.x en Azure DevOps

Pipeline de Azure DevOps que ejecuta [Maester 3.x](https://maester.dev) una vez al mes contra un tenant de Microsoft 365, incluido el [Microsoft Zero Trust Assessment](https://maester.dev/docs/packs/zero-trust-assessment).

Desde Maester 3.0 los tests vienen dentro del módulo, así que este repositorio solo contiene:

| Ruta | Contenido |
| --- | --- |
| `azure-pipelines.yml` | Programación, certificado, conexiones e `Invoke-Maester` |
| `maester-config.json` | Configuración de Maester: tests excluidos, cuentas de emergencia, etc. |
| `custom/` | (Opcional) Tests propios |

Se conecta en modo app-only con certificado a Microsoft Graph, Azure, Exchange Online, Security & Compliance y Microsoft Teams.

## 1. Configurar el tenant

### Certificado

Se usa certificado porque Exchange Online, Security & Compliance, Teams y el Zero Trust Assessment no admiten client secret en modo app-only.

Crear el certificado en Windows:

```powershell
$cert = New-SelfSignedCertificate -Subject 'CN=Maester' -CertStoreLocation Cert:\CurrentUser\My `
  -KeyExportPolicy Exportable -KeySpec Signature -KeyAlgorithm RSA -KeyLength 2048 -HashAlgorithm SHA256 `
  -NotAfter (Get-Date).AddYears(1)
$pwd = Read-Host -AsSecureString 'Contraseña del PFX'
Export-PfxCertificate -Cert $cert -FilePath .\maester.pfx -Password $pwd -CryptoAlgorithmOption AES256_SHA256
Export-Certificate   -Cert $cert -FilePath .\maester.cer
Remove-Item "Cert:\CurrentUser\My\$($cert.Thumbprint)"
```

El `.pfx` (con la clave privada) va a Azure DevOps; el `.cer` (clave pública) va a la App Registration. No subas nunca el `.pfx` al repositorio: `.gitignore` ya lo excluye.

### App Registration

En Entra ID:

1. **App registrations → New registration**, por ejemplo `Maester`.
2. **Certificates & secrets → Certificates → Upload** el `.cer`.
3. **API permissions → Add a permission**, con permisos **Application**:
   - **Microsoft Graph**: los que devuelve `Get-MtGraphScope` (lista en [maester.dev](https://maester.dev/docs/monitoring/azure-devops)).
   - **Microsoft Graph**: los que devuelve `Get-ZtGraphScope`, para el Zero Trust Assessment:

     ```powershell
     Install-Module ZeroTrustAssessment -Scope CurrentUser
     Import-Module ZeroTrustAssessment
     Get-ZtGraphScope
     ```

   - **Office 365 Exchange Online**: `Exchange.ManageAsApp`.
4. **Grant admin consent**.
5. **Roles and administrators**: asignar a la app el rol **Global Reader**. Es el que usan Exchange, Security & Compliance y Teams en modo app-only.
6. **Azure**: asignar a la app el rol **Reader** en el management group raíz o en las suscripciones que se vayan a evaluar.

## 2. Configurar Azure DevOps

En **Pipelines → Library**:

1. **Secure files**: subir el certificado con el nombre `maester.pfx`.
2. **Variable groups**: crear el grupo `maester` con:

   | Variable | Valor | Secreta |
   | --- | --- | --- |
   | `TENANTID` | Directory (tenant) ID | No |
   | `CLIENTID` | Application (client) ID de la app | No |
   | `ORGANIZATION` | Dominio inicial, por ejemplo `contoso.onmicrosoft.com` | No |
   | `CERTPASSWORD` | Contraseña del PFX | **Sí** |

Después, crear el pipeline: **Pipelines → New pipeline → Azure Repos Git →** este repositorio **→ Existing Azure Pipelines YAML file →** `/azure-pipelines.yml`. En la primera ejecución, pulsar **Permit** en el variable group y en el secure file.

## 3. Resultados

Cada ejecución publica:

- El artifact `Maester` con el informe HTML, que incluye el informe del Zero Trust Assessment.
- Un test run `Maester` en la pestaña **Tests**.

Si un servicio no conecta (por ejemplo Teams), el pipeline muestra un aviso y Maester marca esos tests como `Skipped` con el motivo `ServiceNotConnected`. El resto de tests se ejecuta con normalidad.

Con el Zero Trust Assessment, una ejecución tarda del orden de 20 minutos en un tenant mediano, y más en uno grande.

## Personalizar

- **Programación**: el día 1 de cada mes a las 00:00 UTC. Cámbiala en `schedules` de `azure-pipelines.yml`.
- **Versión de Maester**: por defecto se instala la última estable (`latest`). Para fijar una versión, cambia `maesterVersion` o indícala al lanzar el pipeline a mano, por ejemplo `3.0.0`.
- **Zero Trust Assessment**: se ejecuta por defecto. Para una ejecución sin ZTA, desmarca *Run Microsoft Zero Trust Assessment* al lanzar el pipeline, o pon `runZeroTrust` a `false`.
- **Tests excluidos**: `maester-config.json` excluye Microsoft Fabric y Power Platform (requieren permisos adicionales en esos servicios) y la suite australiana ASD. Quita lo que sí quieras evaluar.
- **Cuentas de emergencia**, para que Maester no las cuente como fallos en Conditional Access:

  ```json
  "GlobalSettings": {
    "EmergencyAccessAccounts": [
      { "Type": "User", "UserPrincipalName": "breakglass@contoso.onmicrosoft.com" }
    ]
  }
  ```

- **Desactivar un test**: añadir una fila en `TestSettings`:
  `{ "Id": "MT.1005", "Enabled": false, "Reason": "Motivo" }`.

## Por qué Windows

El job usa `windows-latest` porque el Zero Trust Assessment busca el certificado por thumbprint también en `LocalMachine\My`, que no existe en Linux y hace fallar la conexión. Además, en Windows se ejecutan los tests del assessment que usan los módulos de SharePoint y AIP.

## Renovar el certificado

El certificado caduca al año. Para renovarlo:

1. Generar un certificado nuevo.
2. Subir el `.cer` a la app.
3. Sustituir el secure file `maester.pfx` y `CERTPASSWORD`.
4. Borrar el certificado antiguo de la app.
