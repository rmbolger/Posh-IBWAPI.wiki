# Background

This page will attempt to be a "ported" version of the [Infoblox community](https://community.infoblox.com) post of the same name using Posh-IBWAPI functions. The original version can be found here: <https://community.infoblox.com/t5/API-Integration/The-definitive-list-of-REST-examples/td-p/1214>

All examples assume you have already configured common connection settings with `Set-IBWAPIConfig`. For example:

```powershell
Set-IBWAPIConfig -host gridmaster.test.com -ver latest -cred (Get-Credential)
```

Functions generally output zero or more `PSCustomObject` objects natively parsed from the WAPI's JSON output. In the examples below these objects may be displayed in their original JSON notation for readability. While trying the examples on your own, it can be helpful to convert your own result objects to JSON as well. For example:

```powershell
$hosts = Get-IBObject -type record:host
# output the first host result as JSON
$hosts[0] | ConvertTo-Json
```

# The definitive list of REST examples

A common question we are asked is "Do you have some examples of specific REST calls", or "How can I get started with testing the WAPI?".
 
The API docs are good if you need the technical details, but this post hopes to address the overall fundamentals.
 
## The Basics
- use `Get-IBObject` to get/search
- use `New-IBObject` to add
- use `Set-IBObject` to modify
- use `Remove-IBObject` to remove

If you want to modify an object, you have to use a `Get-IBObject` to read it first. This will give you the `_ref` *(among other basic fields)*, which you will need in order to update that object.

```powershell
# Get a specific host by name (case-insensitive)
$testhost = Get-IBObject -type record:host -filters 'name:=test_host.test.com'

# $testhost contains
{
    "_ref":  "record:host/ZG5zLmhvc3QkLjEubmV0LmR2b2x2ZS5leHRucw:test_host.test.com/default",
    "ipv4addrs":  [
                      {
                          "_ref":  "record:host_ipv4addr/ZG5zLmhvc3RfYWRkcmVzcyQuMS5uZXQuZHZvbHZlLmV4dG5zLjEwLjE3LjYuNC4:192.168.0.1/test_host.test.com/default",
                          "configure_for_dhcp":  false,
                          "host":  "test_host.test.com",
                          "ipv4addr":  "1.1.1.1"
                      }
                  ],
    "name":  "test_host.test.com",
    "view":  "default"
}
```

There are three different ways to modify the host you just queried. All involve slightly different ways of calling `Set-IBObject`. The easiest, particularly if you're making the same change to multiple objects, is usually to just pipe the variable to `Set-IBObject` and provide a template for the changes with `-TemplateObject`. This works because `Set-IBObject` knows how to pull the `_ref` field out of the pipelined object and use it for `-ObjectRef`:

```powershell
# create a template to change the IP address
$template = @{ipv4addrs=@(${ipv4addr='1.1.1.2'})}

# save the change
$testhost | Set-IBObject -template $template
```

The second way involves modifying the variable and then piping it to `Set-IBObject` by itself. This has a tendency to be more difficult because your original variable might contain read-only fields that need to be removed before sending to Infoblox. Otherwise, an error will be thrown. It can also be more tedious to add fields if the original variable doesn't contain the fields you want to edit.

```powershell
# remove the read-only 'host' field from the nested 'record:host_ipv4addr' object
$testhost.ipv4addrs[0].PSObject.Properties.Remove('host')

# change the IP address
$testhost.ipv4addrs[0].ipv4addr = '1.1.1.2'

# add a comment
$testhost | Add-Member @{comment='my test host'}

# save the change
$testhost | Set-IBObject
```

Note: When making POST or PUT requests, it is easier to send the data as 'application/json' in the body of the message, since it lets you send complex data structures in the payload
 
Note: There is no '_return_fields=ALL' option, so if you need are particular field returned, you will have to add it manually to your call with a '_return_fields+=myfield'
