# Background

This page will attempt to be a "ported" version of the [Infoblox community](https://community.infoblox.com) post of the same name using Posh-IBWAPI functions. The original version can be found here: <https://community.infoblox.com/t5/API-Integration/The-definitive-list-of-REST-examples/td-p/1214>

All examples assume you have already configured common connection settings with `Set-IBWAPIConfig`. Most of the functions output one or more `PSCustomObject` natively parsed from the WAPI's JSON output. But in most of these examples, they will be displayed as JSON for readability.

# The definitive list of REST examples

A common question we are asked is "Do you have some examples of specific REST calls", or "How can I get started with testing the WAPI?".
 
The API docs are good if you need the technical details, but this post hopes to address the overall fundamentals.
 
The basics:
- use `Get-IBObject` to get/search
- use `New-IBObject` to add
- use `Set-IBObject` to modify
- use `Remove-IBObject` to remove

If you want to modify an object, you have to use a `Get-IBObject` to read it first.
This will give you the `_ref`, which will be the URL you use to make the update.

```powershell
# Get a specific host by name (case-insensitive)
Get-IBObject -type record:host -filters 'name:=test_host.test.com'

# Returns
{
    "_ref":  "record:host/ZG5zLmhvc3QkLjEubmV0LmR2b2x2ZS5leHRucw:test_host.test.com/default",
    "ipv4addrs":  [
                      {
                          "_ref":  "record:host_ipv4addr/ZG5zLmhvc3RfYWRkcmVzcyQuMS5uZXQuZHZvbHZlLmV4dG5zLjEwLjE3LjYuNC4:192.168.0.1/test_host.test.com/default",
                          "configure_for_dhcp":  false,
                          "host":  "test_host.test.com",
                          "ipv4addr":  "192.168.0.1"
                      }
                  ],
    "name":  "test_host.test.com",
    "view":  "default"
}
```
