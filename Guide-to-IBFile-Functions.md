# Background

The Infoblox WAPI has long supported the `fileop` object type which has a bunch of functions associated with it for uploading and download data to and from the appliance (database backups, certificate uploads, etc). While it is possible to use these upload and download functions via `Invoke-IBFunction`, the process is tedious and requires multiple steps. Uploads are particularly difficult because older versions of PowerShell don't support multipart form data uploads in the native web cmdlets. So you're either forced to upgrade your PowerShell version to 6.1+ or delve into lower level .NET functionality to do the actual file upload step. To address these hassles, `Receive-IBFile` and `Send-IBFile` have been added in Posh-IBWAPI 2.0. Their goal is to turn uploading or downloading data from Infoblox into a single function call.

NOTE: The examples in this guide were written against WAPI 2.10 (NIOS 8.4). If your grid is on an earlier version, functions available and their arguments might be different. Check the docs for your version if you have problems.

# Receive-IBFile

Let's start with downloading data because it's usually easier and probably more common. Here's the function syntax via `Get-Help`

```
SYNTAX
    Receive-IBFile [-FunctionName] <String> [-OutFile] <String> [[-FunctionArgs] <Hashtable>] [[-ObjectType] <String>]
    [[-WAPIHost] <String>] [[-WAPIVersion] <String>] [[-Credential] <PSCredential>] [-SkipCertificateCheck]
    [<CommonParameters>]
```

`FunctionName` and `OutFile` are the only two required parameters. But most WAPI functions will also have at least one input field you need to specify with `FunctionArgs`. `ObjectType` is set to `fileop` by default because that's where most of the upload/download functions live. But depending on your WAPI version, there are a few tied to other object types as well. So if you're using one of those, you'd need to specify that parameter.

We want to download a grid database backup using fileop's `getgriddata` function. To quickly review the docs for the function, run this to open a browser to the fileop object type:

```powershell
Get-IBSchema fileop -LaunchHTML
```

Alternatively, you could query the function details directly. But they're usually not quite as detailed as the HTML version. It's also nice to have a browser window open for reference, but here's how to do it anyway:

```powershell
Get-IBSchema fileop -Functions getgriddata -Detail -NoFields
```

The only thing you should need to care about for a download function are the inputs. To download a basic grid database backup with no discovery data (the default), we only need a single argument:

```powershell
$fArgs = @{ type = 'BACKUP' }
```

Now we just call the function and we're done. Obviously, the time it takes is going to vary based on your environment and the size of your grid. It can also be significantly be faster when using PowerShell Core (more on that later).

```powershell
Receive-IBFile -FunctionName getgriddata -OutFile .\backup.tar.gz -FunctionArgs $fArgs
```

# Send-IBFile

TODO

# A Word About Transfer Speeds

Historically, PowerShell isn't the speediest tool for uploading or downloading large files via the web cmdlets. But there have been significant performance improvements in PowerShell Core, particularly around the web cmdlets. So if you have the choice, definitely choose PowerShell Core over legacy Windows PowerShell as this will directly impact the performance of Posh-IBWAPI. As a completely non-scientific example, a 1 GB file took roughly 23 **seconds** to downloaded PowerShell Core 6.2 on my machine. The same file downloaded on the same system in Windows PowerShell 5.1 took roughly 10 **minutes**. That's about a **2600%** speed increase just for using PowerShell Core.