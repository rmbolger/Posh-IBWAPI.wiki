# Frequently Asked Questions (FAQ)

## Does Posh-IBWAPI work cross platform on Powershell Core?

As of April 2017, Powershell Core is still in Alpha status and I haven't really had time to test it extensively yet. There are a few known issues such as [#2511](https://github.com/PowerShell/PowerShell/issues/2511) that revolve are SSL/TLS problems that break things if you need to use `-IgnoreCertificateValidation`. But everything else basically just wraps `Invoke-RestMethod`. So if that works, the module should work as well.

## The underlying connection was closed: Cloud not establish trust relationship for the SSL/TLS secure channel.

Your Infoblox is either still using a self-signed SSL certificate or the custom certificate it's using is no longer valid. You can ignore certificate validation using the `-IgnoreCertificateValidation` parameter on most functions or set it for the session using `Set-IBWAPIConfig`.

## ConvertTo-Json doesn't seem to be converting all nested objects

There's a `-Depth` parameter that "specifies how many levels of contained objects are included in the JSON representation". The default is 2 which is insufficient for some Infoblox objects. I usually set it to 5 just to be safe.

