# Maester 3.x on Azure DevOps

An Azure DevOps pipeline that runs [Maester 3.x](https://maester.dev) once a month against a Microsoft 365 tenant, including the [Microsoft Zero Trust Assessment](https://maester.dev/docs/packs/zero-trust-assessment).

Since Maester 3.0 the tests ship inside the module, so this repository only holds:

| Path | Contents |
| --- | --- |
| `azure-pipelines.yml` | Schedule, certificate, connections and `Invoke-Maester` |
| `maester-config.json` | Maester configuration: excluded tests, emergency access accounts, etc. |
| `scripts/create-entraid-appregistration.ps1` | Creates the app registration, certificate, permissions and roles |
| `custom/` | (Optional) Your own tests |

It connects app-only with a certificate to Microsoft Graph, Azure, Exchange Online, Security & Compliance and Microsoft Teams.

## 1. Set up the tenant

### Certificate

> [!CAUTION]
> As the [Maester documentation](https://maester.dev/docs/monitoring/azure-devops) says, client secret authentication is not recommended for long-term automation: client secrets expire, require manual rotation and manual updates in your pipeline variables.

This pipeline uses a certificate. Maester recommends workload identity federation when possible, but the Zero Trust Assessment only signs in app-only with a certificate.

The `.pfx` (with the private key) goes to Azure DevOps; the `.cer` (public key) goes to the app registration. Never commit the `.pfx` to the repository: `.gitignore` already excludes it.

### Option A: script (recommended)

[`scripts/create-entraid-appregistration.ps1`](scripts/create-entraid-appregistration.ps1) creates, in one run:

- A single-tenant app registration and its service principal, without a client secret.
- A certificate registered on the app, exported as `.cer` and, with `-ExportPfx`, as a password-protected `.pfx`.
- The application permissions Maester and the Zero Trust Assessment need, with admin consent: 50 Microsoft Graph permissions, `Exchange.ManageAsApp` (Exchange Online and Exchange Online Protection), SharePoint `Sites.FullControl.All` and Rights Management `Application.Read.All`.
- The **Global Reader** and **Security Reader** directory roles.
- Optionally, the Azure **Reader** role on the scopes you pass with `-AzureScope`.

> [!WARNING]
> SharePoint `Sites.FullControl.All` is not read-only: it allows changes and deletion across SharePoint. The Zero Trust Assessment uses it for its SharePoint checks. Remove it from the script if you don't need them.

Run it on Windows as a Global Administrator or Privileged Role Administrator:

```powershell
Connect-MgGraph -TenantId '<tenant-id>' -Scopes 'Application.ReadWrite.All','AppRoleAssignment.ReadWrite.All','RoleManagement.ReadWrite.Directory' -ContextScope Process

# Review the plan without changing anything
.\scripts\create-entraid-appregistration.ps1 -AppName 'Maester' -ExportPfx -WhatIf

# Create the app; add -AzureScope '/subscriptions/<subscription-id>' to assign Azure Reader
.\scripts\create-entraid-appregistration.ps1 -AppName 'Maester' -ExportPfx
```

It writes the `.cer`, the `.pfx` and a JSON summary to `C:\temp\Assessment\Certificates` (change it with `-CertificateOutputPath`), and prints the tenant ID, client ID and certificate thumbprint. Upload the `.pfx` to Azure DevOps as `maester.pfx` (see below). The certificate is valid for two years by default (`-CertificateValidityYears`).

The script can also update an existing app: `-ExistingClientId <client-id> -NewCertificate` adds a new certificate and any missing permissions and roles, keeping the current ones. Run `Get-Help .\scripts\create-entraid-appregistration.ps1 -Full` for every option.

### Option B: manually

Create the certificate on Windows:

```powershell
$cert = New-SelfSignedCertificate -Subject 'CN=Maester' -CertStoreLocation Cert:\CurrentUser\My `
  -KeyExportPolicy Exportable -KeySpec Signature -KeyAlgorithm RSA -KeyLength 2048 -HashAlgorithm SHA256 `
  -NotAfter (Get-Date).AddYears(1)
$pwd = Read-Host -AsSecureString 'PFX password'
Export-PfxCertificate -Cert $cert -FilePath .\maester.pfx -Password $pwd -CryptoAlgorithmOption AES256_SHA256
Export-Certificate   -Cert $cert -FilePath .\maester.cer
Remove-Item "Cert:\CurrentUser\My\$($cert.Thumbprint)"
```

Then, in Entra ID:

1. **App registrations → New registration**, for example `Maester`.
2. **Certificates & secrets → Certificates → Upload** the `.cer`.
3. **API permissions → Add a permission**, with **Application** permissions:
   - **Microsoft Graph**: the ones returned by `Get-MtGraphScope` (listed on [maester.dev](https://maester.dev/docs/monitoring/azure-devops)).
   - **Microsoft Graph**: the ones returned by `Get-ZtGraphScope`, for the Zero Trust Assessment:

     ```powershell
     Install-Module ZeroTrustAssessment -Scope CurrentUser
     Import-Module ZeroTrustAssessment
     Get-ZtGraphScope
     ```

   - **Office 365 Exchange Online**: `Exchange.ManageAsApp`.
4. **Grant admin consent**.
5. **Roles and administrators**: assign the app the **Global Reader** role. Exchange, Security & Compliance and Teams use it for app-only sign-in.
6. **Azure**: assign the app the **Reader** role on the root management group or on the subscriptions to assess.

## 2. Set up Azure DevOps

In **Pipelines → Library**:

1. **Secure files**: upload the certificate as `maester.pfx`.
2. **Variable groups**: create the group `maester` with:

   | Variable | Value | Secret |
   | --- | --- | --- |
   | `TENANTID` | Directory (tenant) ID | No |
   | `CLIENTID` | Application (client) ID of the app | No |
   | `ORGANIZATION` | Initial domain, for example `contoso.onmicrosoft.com` | No |
   | `CERTPASSWORD` | PFX password | **Yes** |

Then create the pipeline: **Pipelines → New pipeline → Azure Repos Git →** this repository **→ Existing Azure Pipelines YAML file →** `/azure-pipelines.yml`. On the first run, select **Permit** for the variable group and the secure file.

## 3. Results

Each run publishes:

- The `Maester` artifact with the HTML report, which includes the Zero Trust Assessment report.
- A `Maester` test run in the **Tests** tab.

If a service fails to connect (for example Teams), the pipeline shows a warning and Maester marks those tests `Skipped` with reason `ServiceNotConnected`. All other tests run as usual.

With the Zero Trust Assessment, a run takes around 20 minutes on a medium-sized tenant, and longer on a large one.

## Customize

- **Schedule**: the 1st of every month at 00:00 UTC. Change it under `schedules` in `azure-pipelines.yml`.
- **Maester version**: the newest stable release is installed by default (`latest`). To pin a version, change `maesterVersion` or set it when you run the pipeline manually, for example `3.0.0`.
- **Zero Trust Assessment**: runs by default. For a run without it, clear *Run Microsoft Zero Trust Assessment* when you run the pipeline, or set `runZeroTrust` to `false`.
- **Excluded tests**: `maester-config.json` excludes Microsoft Fabric and Power Platform (they need extra permissions in those services) and the Australian ASD suite. Remove whatever you do want to assess.
- **Emergency access accounts**, so Maester doesn't report them as Conditional Access failures:

  ```json
  "GlobalSettings": {
    "EmergencyAccessAccounts": [
      { "Type": "User", "UserPrincipalName": "breakglass@contoso.onmicrosoft.com" }
    ]
  }
  ```

- **Disable a test**: add a row to `TestSettings`:
  `{ "Id": "MT.1005", "Enabled": false, "Reason": "Why" }`.

## Why Windows

The job uses `windows-latest` because the Zero Trust Assessment also looks the certificate up by thumbprint in `LocalMachine\My`, which doesn't exist on Linux and makes the connection fail. Windows also runs the assessment tests that use the SharePoint and AIP modules.

## Renew the certificate

The certificate expires after two years with the script, or one year with the manual steps. To renew it:

1. Create a new certificate and add it to the app, for example with `.\scripts\create-entraid-appregistration.ps1 -ExistingClientId <client-id> -NewCertificate -ExportPfx`, or manually by uploading the new `.cer`.
2. Replace the `maester.pfx` secure file and `CERTPASSWORD`.
3. Delete the old certificate from the app.

## License

[MIT](LICENSE)
