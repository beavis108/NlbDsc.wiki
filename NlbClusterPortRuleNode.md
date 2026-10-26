## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **NodeName** | Key | System.String | Specifies the name of the cluster node the settings apply to. |  |
| **InterfaceName** | Key | System.String | Specifies the name of the network interface on the cluster host (`HostName`) to which NLB is bound. |  |
| **IPAddress** | Key | System.String | Specifies the cluster IP address of the port rule. Use `All` for a port rule that applies to all cluster IP addresses. |  |
| **StartPort** | Key | System.UInt16 | Specifies a port within the port range of the port rule, typically its start port. |  |
| **LoadWeight** | Write | System.UInt32 | Specifies the load weight (0 - 100) of the node for the port rule. Only for port rules with the filtering mode `Multiple`. Can not be combined with `EqualLoad = $true`. |  |
| **EqualLoad** | Write | System.Boolean | Specifies if the node uses equal load distribution for the port rule. Only for port rules with the filtering mode `Multiple`. |  |
| **HandlingPriority** | Write | System.UInt32 | Specifies the handling priority (1 - 32) of the node for the port rule. Only for port rules with the filtering mode `Single`. |  |
| **State** | Write | System.String | Specifies if the port rule is enabled or disabled on this node. | `Enabled`, `Disabled` |
| **Drain** | Write | System.Boolean | Specifies if existing connections are drained before the port rule is disabled on the node. Defaults to `$false`. |  |
| **DrainTimeout** | Write | System.UInt32 | Specifies the number of minutes to wait for the drain operation before the port rule is disabled. |  |
| **HostName** | Write | System.String | Specifies the name of a cluster host used to manage the cluster. Defaults to the local node. |  |
| **Mode** | Read | System.String | Returns the filtering mode of the port rule. |  |

## Description

This resource is used to configure the node specific settings of a port rule
of a Network Load Balancing (NLB) cluster:

- `LoadWeight` or `EqualLoad` for port rules with the filtering mode
  `Multiple` (`Set-NlbClusterPortRuleNodeWeight`).
- `HandlingPriority` for port rules with the filtering mode `Single`
  (`Set-NlbClusterPortRuleNodeHandlingPriority`).
- `State` to enable or disable the port rule on this node only
  (`Enable-NlbClusterPortRule`, `Disable-NlbClusterPortRule` with optional
  `Drain`).

Only the properties that are specified are evaluated. Properties that do not
apply to the filtering mode of the port rule are ignored with a verbose
message, so a configuration does not drift when the filtering mode is changed.

The load weight is relative: the share of traffic of a node is its load weight
divided by the sum of the load weights of all nodes. A load weight of `0`
prevents the node from handling traffic for the port rule.

## Requirements

- Target machine must be running Windows Server 2012 or later.
- The port rule must already exist, e.g. created with the resource
  [NlbClusterPortRule](NlbClusterPortRule).
- The node must already be a member of the cluster.

## Known issues

- The handling priority of each node must be unique per port rule.

All issues are not listed here, see [all open issues](https://github.development.tega.intranetbw.de/ChristophMeyer/NlbDsc/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+NlbClusterPortRuleNode).

## Examples

### Example 1

This example shows how to distribute the traffic of the port rule for ports 80 -
443 unevenly: web01 gets 70 percent, web02 30 percent.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'NlbDsc'

    node localhost {

        NlbClusterPortRuleNode Web01Weight {
            NodeName      = 'web01.contoso.com'
            InterfaceName = 'NLB'
            IPAddress     = 'All'
            StartPort     = 80
            LoadWeight    = 70
        }

        NlbClusterPortRuleNode Web02Weight {
            NodeName      = 'web02.contoso.com'
            InterfaceName = 'NLB'
            IPAddress     = 'All'
            StartPort     = 80
            LoadWeight    = 30
        }
    }
}
```

### Example 2

This example shows an active/passive configuration for a port rule with the
filtering mode Single: web01 handles all traffic for port 1433 (handling
priority 1), web02 takes over when web01 fails.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'NlbDsc'

    node localhost {

        NlbClusterPortRule Sql {
            InterfaceName = 'NLB'
            IPAddress     = '192.168.10.100'
            StartPort     = 1433
            EndPort       = 1433
            Protocol      = 'Tcp'
            Mode          = 'Single'
        }

        NlbClusterPortRuleNode SqlPrimary {
            NodeName         = 'web01.contoso.com'
            InterfaceName    = 'NLB'
            IPAddress        = '192.168.10.100'
            StartPort        = 1433
            HandlingPriority = 1
            DependsOn        = '[NlbClusterPortRule]Sql'
        }

        NlbClusterPortRuleNode SqlSecondary {
            NodeName         = 'web02.contoso.com'
            InterfaceName    = 'NLB'
            IPAddress        = '192.168.10.100'
            StartPort        = 1433
            HandlingPriority = 2
            DependsOn        = '[NlbClusterPortRule]Sql'
        }
    }
}
```

### Example 3

This example shows how to disable the port rule for port 80 on a single node
only. Existing connections are drained for at most 5 minutes.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'NlbDsc'

    node localhost {

        NlbClusterPortRuleNode Web02NoHttp {
            NodeName      = 'web02.contoso.com'
            InterfaceName = 'NLB'
            IPAddress     = 'All'
            StartPort     = 80
            State         = 'Disabled'
            Drain         = $true
            DrainTimeout  = 5
        }
    }
}
```
