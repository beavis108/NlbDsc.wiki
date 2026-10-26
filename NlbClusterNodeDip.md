## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **InterfaceName** | Key | System.String | Specifies the name of the network interface on the cluster host (`HostName`) to which NLB is bound. |  |
| **IPAddress** | Key | System.String | Specifies the dedicated IP address (IPv4 or IPv6) of the node. |  |
| **NodeName** | Write | System.String | Specifies the name of the cluster node the dedicated IP address belongs to. Defaults to the local node. |  |
| **SubnetMask** | Write | System.String | Specifies the subnet mask of the dedicated IP address. Only evaluated when specified. |  |
| **HostName** | Write | System.String | Specifies the name of a cluster host used to manage the cluster. Defaults to the local node. |  |
| **Ensure** | Write | System.String | Specifies if the dedicated IP address should be present or absent. Defaults to `Present`. | `Present`, `Absent` |

## Description

This resource is used to add or remove a dedicated IP address (DIP) of a node
of a Network Load Balancing (NLB) cluster (`Add-NlbClusterNodeDip`,
`Remove-NlbClusterNodeDip`). IPv4 and IPv6 addresses are supported.

NLB never load balances traffic for a dedicated IP address - it is used to
reach a specific node.

When `SubnetMask` is specified and differs from the subnet mask of an
existing dedicated IP address, the address is removed and added again with
the new subnet mask, because `Set-NlbClusterNodeDip` can only change the
address itself.

## Requirements

- Target machine must be running Windows Server 2012 or later.
- The node must already be a member of the cluster.

## Known issues

- To replace a dedicated IP address by another one, declare the old address
  with `Ensure = 'Absent'` and the new address with `Ensure = 'Present'`.

All issues are not listed here, see [all open issues](https://github.development.tega.intranetbw.de/ChristophMeyer/NlbDsc/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+NlbClusterNodeDip).

## Examples

### Example 1

This example shows how to add a dedicated IP address to the local cluster node.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'NlbDsc'

    node localhost {

        NlbClusterNodeDip ManagementAddress {
            InterfaceName = 'NLB'
            IPAddress     = '192.168.10.21'
            SubnetMask    = '255.255.255.0'
        }
    }
}
```
