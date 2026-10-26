## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **InterfaceName** | Key | System.String | Specifies the name of the network interface on the cluster host (`HostName`) to which NLB is bound. |  |
| **IPAddress** | Key | System.String | Specifies the virtual IP address (IPv4 or IPv6) of the cluster. |  |
| **SubnetMask** | Write | System.String | Specifies the subnet mask of the virtual IP address. Only evaluated when specified. |  |
| **HostName** | Write | System.String | Specifies the name of a cluster host used to manage the cluster. Defaults to the local node. |  |
| **Ensure** | Write | System.String | Specifies if the virtual IP address should be present or absent. Defaults to `Present`. | `Present`, `Absent` |
| **IsPrimary** | Read | System.Boolean | Returns whether the virtual IP address is the primary IP address of the cluster. |  |

## Description

This resource is used to add or remove an additional virtual IP address (VIP)
of a Network Load Balancing (NLB) cluster (`Add-NlbClusterVip`,
`Remove-NlbClusterVip`). IPv4 and IPv6 addresses are supported.

The primary IP address of the cluster is managed by the resource
[NlbClusterDeployment](NlbClusterDeployment). It can not be removed or
changed with this resource.

When `SubnetMask` is specified and differs from the subnet mask of an
existing virtual IP address, the address is removed and added again with the
new subnet mask, because `Set-NlbClusterVip` can only change the address
itself.

## Requirements

- Target machine must be running Windows Server 2012 or later.
- The NLB cluster must already exist.

## Known issues

- To replace a virtual IP address by another one, declare the old address
  with `Ensure = 'Absent'` and the new address with `Ensure = 'Present'`.

All issues are not listed here, see [all open issues](https://github.development.tega.intranetbw.de/ChristophMeyer/NlbDsc/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+NlbClusterVip).

## Examples

### Example 1

This example shows how to add an additional IPv4 and an IPv6 virtual IP address
to the NLB cluster and how to remove an old one.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'NlbDsc'

    node localhost {

        NlbClusterVip ApiIPv4 {
            InterfaceName = 'NLB'
            IPAddress     = '192.168.10.101'
            SubnetMask    = '255.255.255.0'
        }

        NlbClusterVip ApiIPv6 {
            InterfaceName = 'NLB'
            IPAddress     = '2001:db8:10::101'
        }

        NlbClusterVip OldAddress {
            InterfaceName = 'NLB'
            IPAddress     = '192.168.10.150'
            Ensure        = 'Absent'
        }
    }
}
```
