---
title: Download your app's source code with PowerShell
description: Learn how app owners and administrators can use PowerShell to download source code for Power Apps Vibe and Microsoft 365 Copilot App Builder apps.
author: szlo
reviewer: joshuapartlow
ms.author: szlo
ms.reviewer: joshuapa
ms.date: 12/01/2026
ms.topic: how-to
ms.service: powerapps
ms.custom: vibe
---

# Download your app's source code with PowerShell

App owners and administrators can use PowerShell to download source code for apps created in **Power Apps Vibe** or **Microsoft 365 Copilot App Builder**, without opening either authoring experience. This script can be used after the Vibe and App Builder authoring surfaces are deprecated on December 31, 2026. Both procedures apply to Vibe and App Builder apps and download source code as a .zip file. You can then use that .zip file to rebuild the app in Apps in Copilot Studio or Copilot Cowork.

For migration options and requirements, see [Migrate apps created from Power Apps Vibe](migrate-apps.md) or [Migrate apps from App Builder](/copilot/manage/app-builder-migration).

> [!IMPORTANT]
> Each script only downloads **one app at a time**. Neither script downloads all apps in an environment or tenant. To download more apps, run the appropriate script separately for each app, using its environment ID, app ID, and a different output filename. The app must still be available through Power Apps and have downloadable source code.

## Prerequisites

Before you use either procedure, collect the following information and check your access.

| Requirement | What you need |
| --- | --- |
| Environment ID | The ID of the environment that contains the app. It appears after `/play/e/` in the app's Power Apps play URL. |
| App ID | The ID of the single app you want to download. It appears after `/app/` or `/a/` in the play URL. |
| Tenant ID | If the play URL includes `tenantId`, keep it so the script signs you in to the specified tenant. |
| App URL | A Power Apps play URL containing the environment ID and app ID, in the format shown in the next section. Both scripts accept the URL rather than separate ID parameters. |
| Windows PowerShell | A Windows computer with **Windows PowerShell 5.1**. Neither script runs in PowerShell 7 or later. |
| PowerShell module | Permission to install the module for your chosen procedure if it isn't already installed. The app owner and administrator procedures use different modules. |
| Output folder | An existing local folder where you can save the script and the downloaded .zip file. |

Use the account and procedure that match your role:

| Role | Required access | Procedure |
| --- | --- | --- |
| App owner | Sign in with the account you used to create the app. | [Download as the app owner](#download-as-the-app-owner) |
| Administrator | Sign in with an account authorized to administer the target environment and retrieve the app through `Get-AdminPowerApp`. Local administrator rights on your computer don't grant this access. | [Download as an administrator](#download-as-an-administrator) |

Both scripts download source code only. They don't export records from Dataverse tables or SharePoint lists, migrate connections or permissions, or create a new app. Your rebuilt app needs access to its data sources.

### Get the environment ID, app ID, and app URL

Use the Power Apps play link you saved or shared for your app. It has this format:

```text
https://apps.powerapps.com/play/e/<environment-id>/app/<app-id>?tenantId=<tenant-id>
```

The environment ID identifies where the app is stored. The app ID identifies the app to download. If the URL includes `tenantId`, keep it so the script signs you in to the specified tenant.

> [!IMPORTANT]
> Some play links use `/a/` instead of `/app/`. Before you pass the link to the script, replace only `/a/` with `/app/`. Keep the environment ID, app ID, and tenant ID unchanged.

For example:

```text
Original: https://apps.powerapps.com/play/e/<environment-id>/a/<app-id>?tenantId=<tenant-id>
Use:      https://apps.powerapps.com/play/e/<environment-id>/app/<app-id>?tenantId=<tenant-id>
```

Neither script accepts a Vibe editing URL or a Microsoft 365 Copilot URL. If you have the environment ID and app ID but not the play link, use them to construct the URL in the format shown above. If you don't have the IDs, ask your administrator to help identify the app and its environment.

## Download as the app owner

Use this procedure to download an app you created. It uses the maker module, `Microsoft.PowerApps.PowerShell`, and the `Get-PowerApp` cmdlet. To download an app as an administrator instead, use [Download as an administrator](#download-as-an-administrator).

### Step 1: Install the maker module

1. Open the Windows **Start** menu, enter **Windows PowerShell**, and open **Windows PowerShell**.
1. Check your PowerShell version:

   ```powershell
   $PSVersionTable.PSVersion
   ```

   Use version **5.1**. If you're using PowerShell 7 or later, close it and open `powershell.exe`, not `pwsh.exe`.

1. If the maker module isn't already installed, run:

   ```powershell
   Install-Module -Name Microsoft.PowerApps.PowerShell -Scope CurrentUser -AllowClobber
   ```

   Review any installation prompts. Follow your organization's requirements for installing PowerShell modules.

The `-Scope CurrentUser` parameter installs the module for your Windows account. You don't need to run PowerShell as a local administrator for this installation.

For more information, see [PowerShell support for Power Apps and Power Automate](/power-platform/admin/powerapps-powershell).

### Step 2: Save the app owner script

Copy the following script into a text editor and save it as `Download-PowerAppSource.ps1` in your Downloads folder.

If you use Notepad, set **Save as type** to **All files** so the file isn't saved as `Download-PowerAppSource.ps1.txt`. If you received the script as `Download-PowerAppSource.txt`, change the filename extension from `.txt` to `.ps1`. Renaming the file doesn't run it.

```powershell
#Requires -Version 5.1
<#
.SYNOPSIS
Downloads an app's source ZIP using the Power Apps maker cmdlets.
.DESCRIPTION
Run in Windows PowerShell 5.1 with Microsoft.PowerApps.PowerShell installed.
Signs in interactively. The app must expose appUris.codeAppSourceUri.value;
not every app has downloadable source. Existing files require -Force.
.EXAMPLE
.\Download-PowerAppSource.ps1 -AppUrl 'https://apps.powerapps.com/play/e/ENVIRONMENT-ID/app/APP-ID?tenantId=TENANT-ID'
#>
[CmdletBinding()]
param(
    [Parameter(Mandatory = $true)]
    [uri]$AppUrl,

    [string]$OutFile,

    [switch]$Force
)

$ErrorActionPreference = 'Stop'

if ($PSVersionTable.PSEdition -eq 'Core') {
    throw 'Run this script with Windows PowerShell 5.1 (powershell.exe), not pwsh.exe.'
}

$appPath = [regex]::Match(
    $AppUrl.AbsolutePath,
    '^/play/e/(?<environment>[^/]+)/app/(?<app>[0-9a-fA-F-]{36})/?$'
)
if ($AppUrl.Scheme -ne 'https' -or
    $AppUrl.Host -ne 'apps.powerapps.com' -or
    -not $appPath.Success) {
    throw 'Provide an HTTPS apps.powerapps.com/play/e/ENVIRONMENT/app/APP-ID URL.'
}

$appName = ([guid]$appPath.Groups['app'].Value).ToString()
$environmentName = [uri]::UnescapeDataString($appPath.Groups['environment'].Value)
$signInParameters = @{}
$tenantQuery = [regex]::Match($AppUrl.Query, '(?i)(?:^\?|&)tenantId=([^&]+)')
if ($tenantQuery.Success) {
    $signInParameters.TenantID = ([guid][uri]::UnescapeDataString(
        $tenantQuery.Groups[1].Value
    )).ToString()
}

if ([string]::IsNullOrWhiteSpace($OutFile)) {
    $OutFile = Join-Path (Get-Location).Path "$appName-source.zip"
}
$destination = $ExecutionContext.SessionState.Path.GetUnresolvedProviderPathFromPSPath($OutFile)
$directory = Split-Path -Parent $destination
if (-not (Test-Path -LiteralPath $directory -PathType Container)) {
    throw "Output directory does not exist: $directory"
}
if (Test-Path -LiteralPath $destination) {
    if (-not (Test-Path -LiteralPath $destination -PathType Leaf)) {
        throw "Output path is not a file: $destination"
    }
    if (-not $Force) {
        throw "Output file already exists. Use -Force to replace it: $destination"
    }
}

Import-Module Microsoft.PowerApps.PowerShell -ErrorAction Stop
Add-PowerAppsAccount @signInParameters -ErrorAction Stop | Out-Null
$apps = @(Get-PowerApp -AppName $appName -EnvironmentName $environmentName -ErrorAction Stop)
if ($apps.Count -ne 1 -or $apps[0].AppName -ne $appName) {
    throw "Could not retrieve app $appName. Check the app ID and your access permissions."
}
$app = $apps[0]
if ($app.EnvironmentName -ne $environmentName) {
    throw "The returned app does not belong to environment $environmentName."
}

# codeAppPackageUri is the built app, not its editable source.
$sourceUrl = $app.Internal.properties.appUris.codeAppSourceUri.value
if ([string]::IsNullOrWhiteSpace($sourceUrl)) {
    throw "App $appName does not expose a source ZIP at appUris.codeAppSourceUri.value."
}
$sourceUri = $null
if (-not [uri]::TryCreate($sourceUrl, [UriKind]::Absolute, [ref]$sourceUri) -or
    $sourceUri.Scheme -ne 'https') {
    throw 'The source download link in the app metadata is not an absolute HTTPS URL.'
}

$temporaryPath = Join-Path $directory ([System.IO.Path]::GetRandomFileName())
try {
    # The metadata contains a signed URL; do not log it or attach a bearer token.
    Invoke-WebRequest -UseBasicParsing -Uri $sourceUri -OutFile $temporaryPath -ErrorAction Stop
    Add-Type -AssemblyName System.IO.Compression.FileSystem
    $archive = [System.IO.Compression.ZipFile]::OpenRead($temporaryPath)
    try {
        $entryCount = $archive.Entries.Count
        if ($entryCount -eq 0) {
            throw 'The source download returned an empty ZIP archive.'
        }
    }
    finally {
        $archive.Dispose()
    }

    Move-Item -LiteralPath $temporaryPath -Destination $destination -Force:$Force
    $file = Get-Item -LiteralPath $destination
    [pscustomobject]@{
        AppName         = $appName
        DisplayName     = $app.DisplayName
        EnvironmentName = $environmentName
        OutFile         = $file.FullName
        Bytes           = $file.Length
        Entries         = $entryCount
    }
}
finally {
    if (Test-Path -LiteralPath $temporaryPath) {
        Remove-Item -LiteralPath $temporaryPath -Force
    }
}
```

### Step 3: Download one app

1. In Windows PowerShell 5.1, run the following command. Replace `<app-play-url>` with the URL you prepared in [Prerequisites](#prerequisites). If you saved the script somewhere else, update the script path.

   ```powershell
   & "$env:USERPROFILE\Downloads\Download-PowerAppSource.ps1" `
       -AppUrl '<app-play-url>' `
       -OutFile "$env:USERPROFILE\Downloads\app-source.zip"
   ```

1. If Windows PowerShell shows a security warning for the downloaded script, review it. If you trust the script and your organization permits it, enter **R** to **Run once**, and then press **Enter**.
1. If prompted, sign in with the account you used to create the app. If a valid session is already available, a sign-in prompt might not appear.
1. Wait for the command to finish.

The command downloads only the app identified by the environment ID and app ID in the URL. Continue to [Check your download](#check-your-download).

## Download as an administrator

Use this procedure to download an app in an environment you're authorized to administer, including an app created by another person. It uses the administration module, `Microsoft.PowerApps.Administration.PowerShell`, and the `Get-AdminPowerApp` cmdlet.

### Step 1: Install the administrator module

1. Open **Windows PowerShell** (`powershell.exe`), not PowerShell 7 (`pwsh.exe`).
1. Check that you're using version **5.1**:

   ```powershell
   $PSVersionTable.PSVersion
   ```

1. If the administration module isn't already installed, run:

   ```powershell
   Install-Module -Name Microsoft.PowerApps.Administration.PowerShell -Scope CurrentUser
   ```

   Review any installation prompts. Follow your organization's requirements for installing PowerShell modules.

The `-Scope CurrentUser` parameter installs the module for your Windows account. It doesn't grant administrative access to Power Platform. You must sign in with an account authorized to administer the target environment.

### Step 2: Save the administrator script

Copy the following script into a text editor and save it as `Download-AdminPowerAppSource.ps1` in your Downloads folder.

If you use Notepad, set **Save as type** to **All files**. If you received the script as `Download-AdminPowerAppSource.txt`, change the filename extension from `.txt` to `.ps1`. Renaming the file doesn't run it.

```powershell
#Requires -Version 5.1
<#
.SYNOPSIS
Downloads an app's source ZIP using the Power Apps admin cmdlets.
.DESCRIPTION
Run in Windows PowerShell 5.1 with Microsoft.PowerApps.Administration.PowerShell
installed. Signs in interactively with an account authorized to administer the
target environment. The app must expose appUris.codeAppSourceUri.value; not every
app has downloadable source. Existing files require -Force.
.EXAMPLE
.\Download-AdminPowerAppSource.ps1 -AppUrl 'https://apps.powerapps.com/play/e/ENVIRONMENT-ID/app/APP-ID?tenantId=TENANT-ID'
#>
[CmdletBinding()]
param(
    [Parameter(Mandatory = $true)]
    [uri]$AppUrl,

    [string]$OutFile,

    [switch]$Force
)

$ErrorActionPreference = 'Stop'

if ($PSVersionTable.PSEdition -eq 'Core') {
    throw 'Run this script with Windows PowerShell 5.1 (powershell.exe), not pwsh.exe.'
}

$appPath = [regex]::Match(
    $AppUrl.AbsolutePath,
    '^/play/e/(?<environment>[^/]+)/app/(?<app>[0-9a-fA-F-]{36})/?$'
)
if ($AppUrl.Scheme -ne 'https' -or
    $AppUrl.Host -ne 'apps.powerapps.com' -or
    -not $appPath.Success) {
    throw 'Provide an HTTPS apps.powerapps.com/play/e/ENVIRONMENT/app/APP-ID URL.'
}

$appName = ([guid]$appPath.Groups['app'].Value).ToString()
$environmentName = [uri]::UnescapeDataString($appPath.Groups['environment'].Value)
$signInParameters = @{}
$tenantQuery = [regex]::Match($AppUrl.Query, '(?i)(?:^\?|&)tenantId=([^&]+)')
if ($tenantQuery.Success) {
    $signInParameters.TenantID = ([guid][uri]::UnescapeDataString(
        $tenantQuery.Groups[1].Value
    )).ToString()
}

if ([string]::IsNullOrWhiteSpace($OutFile)) {
    $OutFile = Join-Path (Get-Location).Path "$appName-source.zip"
}
$destination = $ExecutionContext.SessionState.Path.GetUnresolvedProviderPathFromPSPath($OutFile)
$directory = Split-Path -Parent $destination
if (-not (Test-Path -LiteralPath $directory -PathType Container)) {
    throw "Output directory does not exist: $directory"
}
if (Test-Path -LiteralPath $destination) {
    if (-not (Test-Path -LiteralPath $destination -PathType Leaf)) {
        throw "Output path is not a file: $destination"
    }
    if (-not $Force) {
        throw "Output file already exists. Use -Force to replace it: $destination"
    }
}

Import-Module Microsoft.PowerApps.Administration.PowerShell -ErrorAction Stop
Add-PowerAppsAccount @signInParameters -ErrorAction Stop | Out-Null
$apps = @(Get-AdminPowerApp -AppName $appName -EnvironmentName $environmentName -ErrorAction Stop)
if ($apps.Count -eq 1 -and $apps[0].Error) {
    $response = $apps[0]
    throw "Get-AdminPowerApp failed (HTTP $($response.StatusCode), $($response.Error.Code)): $($response.Error.Message)"
}
if ($apps.Count -ne 1 -or $apps[0].AppName -ne $appName) {
    throw "Could not retrieve app $appName. Check the app ID and your admin permissions for environment $environmentName."
}
$app = $apps[0]
if ($app.EnvironmentName -ne $environmentName) {
    throw "The returned app does not belong to environment $environmentName."
}

# codeAppPackageUri is the built app, not its editable source.
$sourceUrl = $app.Internal.properties.appUris.codeAppSourceUri.value
if ([string]::IsNullOrWhiteSpace($sourceUrl)) {
    throw "App $appName does not expose a source ZIP at appUris.codeAppSourceUri.value."
}
$sourceUri = $null
if (-not [uri]::TryCreate($sourceUrl, [UriKind]::Absolute, [ref]$sourceUri) -or
    $sourceUri.Scheme -ne 'https') {
    throw 'The source download link in the app metadata is not an absolute HTTPS URL.'
}

$temporaryPath = Join-Path $directory ([System.IO.Path]::GetRandomFileName())
try {
    # The metadata contains a signed URL; do not log it or attach a bearer token.
    Invoke-WebRequest -UseBasicParsing -Uri $sourceUri -OutFile $temporaryPath -ErrorAction Stop
    Add-Type -AssemblyName System.IO.Compression.FileSystem
    $archive = [System.IO.Compression.ZipFile]::OpenRead($temporaryPath)
    try {
        $entryCount = $archive.Entries.Count
        if ($entryCount -eq 0) {
            throw 'The source download returned an empty ZIP archive.'
        }
    }
    finally {
        $archive.Dispose()
    }

    Move-Item -LiteralPath $temporaryPath -Destination $destination -Force:$Force
    $file = Get-Item -LiteralPath $destination
    [pscustomobject]@{
        AppName         = $appName
        DisplayName     = $app.DisplayName
        EnvironmentName = $environmentName
        OutFile         = $file.FullName
        Bytes           = $file.Length
        Entries         = $entryCount
    }
}
finally {
    if (Test-Path -LiteralPath $temporaryPath) {
        Remove-Item -LiteralPath $temporaryPath -Force
    }
}
```

### Step 3: Download one app

1. In Windows PowerShell 5.1, run the following command. Replace `<app-play-url>` with the URL you prepared in [Prerequisites](#prerequisites). If you saved the script somewhere else, update the script path.

   ```powershell
   & "$env:USERPROFILE\Downloads\Download-AdminPowerAppSource.ps1" `
       -AppUrl '<app-play-url>' `
       -OutFile "$env:USERPROFILE\Downloads\app-source.zip"
   ```

1. If Windows PowerShell shows a security warning, review it. If you trust the script and your organization permits it, enter **R** to **Run once**, and then press **Enter**.
1. If prompted, sign in with an account authorized to administer the app's environment. If a valid session is already available, a sign-in prompt might not appear.
1. Wait for the command to finish.

The command downloads only the app identified by the environment ID and app ID in the URL. It doesn't enumerate or download other apps in the environment.

## Check your download

When either script succeeds, it returns these details:

| Field | Description |
| --- | --- |
| `AppName` | The ID of the app you downloaded. |
| `DisplayName` | The app's display name. |
| `EnvironmentName` | The environment that contains the app. |
| `OutFile` | The full path to the downloaded .zip file. |
| `Bytes` | The downloaded file's size in bytes. |
| `Entries` | The number of file and directory entries in the .zip file. |

Confirm that the app and environment match the app you intended to download. Open the folder shown in `OutFile` and confirm that the .zip file is there.

Both scripts check that the download is a readable, nonempty .zip archive before saving it to the destination. Neither script builds or runs the app.

## Download another app or replace an existing file

To download another app, run the appropriate script again with that app's URL and a different output filename. Each run downloads only one app.

Neither script overwrites an existing file unless you add `-Force`. To replace a previous download as the app owner:

```powershell
& "$env:USERPROFILE\Downloads\Download-PowerAppSource.ps1" `
    -AppUrl '<app-play-url>' `
    -OutFile "$env:USERPROFILE\Downloads\app-source.zip" `
    -Force
```

To replace a previous download as an administrator:

```powershell
& "$env:USERPROFILE\Downloads\Download-AdminPowerAppSource.ps1" `
    -AppUrl '<app-play-url>' `
    -OutFile "$env:USERPROFILE\Downloads\app-source.zip" `
    -Force
```

If you omit `-OutFile`, either script saves the download in your current PowerShell folder as `<app-id>-source.zip`.

## Rebuild your app

Keep the downloaded .zip file. To use it for manual migration, attach it to your migration prompt without extracting it first.

To prepare your data details, choose where to rebuild, and write your prompt, follow the instructions for the experience where you created your app:

- **Power Apps Vibe:** [Migrate apps created from Power Apps Vibe](migrate-apps.md#option-2-manual-migration).
- **Microsoft 365 Copilot App Builder:** [Migrate apps from App Builder](/copilot/manage/app-builder-migration).

Downloading the source code doesn't migrate the app or its data. After rebuilding, test the new app's screens, workflows, data connections, and sharing before relying on it.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| The script says to use Windows PowerShell 5.1. | Open **Windows PowerShell** (`powershell.exe`), not PowerShell 7 (`pwsh.exe`). |
| A Power Apps module can't be found. | Install `Microsoft.PowerApps.PowerShell` for the app owner script or `Microsoft.PowerApps.Administration.PowerShell` for the administrator script. Use Windows PowerShell 5.1 and the same Windows account that runs the script. |
| The script rejects the app URL. | Use an HTTPS `apps.powerapps.com/play/e/<environment-id>/app/<app-id>` URL. If your link uses `/a/`, replace that segment with `/app/`. |
| The script appears to wait without showing a sign-in prompt. | Check the PowerShell window for a **Run once** security prompt. The script can't start sign-in until you respond. |
| PowerShell blocks the script or reports an authorization error before sign-in. | Run it directly in an interactive Windows PowerShell window so you can see any prompts. If your organization's policy blocks it, contact your administrator. Don't bypass the policy. |
| The app can't be retrieved, or access is denied. | Check the app and environment IDs and tenant. For the app owner script, sign in with the account you used to create the app. For the administrator script, use an account authorized to administer the target environment. |
| The script reports that `appUris.codeAppSourceUri.value` is missing. | Power Apps didn't return a source-download link for the app. Confirm that you selected the correct app. If the issue continues, contact your administrator or Microsoft support. |
| The output directory doesn't exist. | Create the folder, or set `-OutFile` to a file in an existing folder. |
| The output file already exists. | Choose a different output filename, or use `-Force` if you intend to replace the file. |
| The download fails or isn't a readable, nonempty .zip archive. | Check your network connection and run the script again. If it continues to fail, keep the error message and contact your administrator or Microsoft support. |

## Related content

- [Migrate apps created from Power Apps Vibe](migrate-apps.md)
- [Migrate apps from App Builder](/copilot/manage/app-builder-migration)
- [PowerShell support for Power Apps and Power Automate](/power-platform/admin/powerapps-powershell)
