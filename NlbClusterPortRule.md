## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **InterfaceName** | Key | System.String | Specifies the name of the network interface on the cluster host to which NLB is bound, e.g. `Ethernet`. |  |
| **IPAddress** | Key | System.String | Specifies the cluster IP address the port rule applies to. Use `All` for a port rule that applies to all cluster IP addresses. |  |
| **StartPort** | Key | System.UInt16 | Specifies the start port of the port rule. Valid values are 0 through 65535. |  |
| **EndPort** | Required | System.UInt16 | Specifies the end port of the port rule. Valid values are 0 through 65535 and must be greater than or equal to `StartPort`. |  |
| **Protocol** | Write | System.String | Specifies the protocol of the port rule. Defaults to `Both`. | `Both`, `Tcp`, `Udp` |
| **Mode** | Write | System.String | Specifies the filtering mode of the port rule. Defaults to `Multiple`. | `Single`, `Multiple`, `Disabled` |
| **Affinity** | Write | System.String | Specifies the client affinity of the port rule. Only used when `Mode` is `Multiple`. Defaults to `Single`. | `None`, `Single`, `Network` |
| **Timeout** | Write | System.UInt32 | Specifies the timeout in minutes for the client affinity. Only used when `Mode` is `Multiple`. Valid values are 0 through 240. Defaults to `0`. |  |
| **HostName** | Write | System.String | Specifies the name of the cluster host the port rule is configured on. Defaults to the local node. |  |
| **State** | Write | System.String | Specifies if the port rule should be enabled or disabled on all cluster nodes (`Enable-NlbClusterPortRule`/`Disable-NlbClusterPortRule -ClusterWide`). Only evaluated when specified. | `Enabled`, `Disabled` |
| **Drain** | Write | System.Boolean | Specifies if existing connections are drained before the port rule is disabled. Defaults to `$false`. |  |
| **DrainTimeout** | Write | System.UInt32 | Specifies the number of minutes to wait for the drain operation before the port rule is disabled. |  |
| **Ensure** | Write | System.String | Specifies if the port rule should be present or absent. Defaults to `Present`. | `Present`, `Absent` |

## Description

This resource is used to add, update or remove a port rule of a Network Load
Balancing (NLB) cluster.

A port rule is identified by the interface the cluster is bound to, the cluster
IP address (`IPAddress`) and the port given in `StartPort`. The resource looks
for an existing rule with the same IP address whose port range contains
`StartPort`. If such a rule exists it is updated in place, otherwise a new rule
is added. This allows to change the default port rule (`0` - `65535`) that NLB
creates together with a new cluster.

Use `IPAddress = 'All'` for a port rule that applies to all cluster IP addresses
(this is also how the default port rule is configured).

`State` enables or disables the port rule on all cluster nodes
(`Enable-NlbClusterPortRule -ClusterWide` / `Disable-NlbClusterPortRule
-ClusterWide`). It is only evaluated when it is specified, so it does not
conflict with node specific states set by
[NlbClusterPortRuleNode](NlbClusterPortRuleNode). With `Drain = $true`
existing connections are drained (at most `DrainTimeout` minutes) before the
rule is disabled.

Node specific settings of a port rule (load weight, handling priority, state
on a single node) are managed with the resource
[NlbClusterPortRuleNode](NlbClusterPortRuleNode).

`Affinity` and `Timeout` are only applied and evaluated when `Mode` is
`Multiple`, because NLB ignores them for the other filtering modes.

## Requirements

- Target machine must be running Windows Server 2012 or later.
- The NLB cluster must already exist, e.g. created with the resource
  [NlbClusterDeployment](NlbClusterDeployment). Use `DependsOn` to make sure
  the cluster is created first.

## Known issues

- With `Ensure = 'Absent'` the rule that covers `StartPort` is removed, even
  if its port range is larger than the range given in the configuration.

All issues are not listed here, see [all open issues](https://github.development.tega.intranetbw.de/ChristophMeyer/NlbDsc/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+NlbClusterPortRule).

## Examples

### Example 1

This example shows how to change the default port rule that NLB creates together
with a new cluster (all cluster IP addresses, ports 0 - 65535) to TCP only
without client affinity.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'NlbDsc'

    node localhost {

        NlbClusterPortRule DefaultPortRule {
            InterfaceName = 'NLB'
            IPAddress     = 'All'
            StartPort     = 0
            EndPort       = 65535
            Protocol      = 'Tcp'
            Mode          = 'Multiple'
            Affinity      = 'None'
        }
    }
}
```

### Example 2

This example shows how to create a cluster and to add two port rules for HTTP
and HTTPS that only apply to the cluster IP address 192.168.10.100. HTTPS uses
single affinity with a timeout of 30 minutes.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'NlbDsc'

    node localhost {

        NlbClusterDeployment WebCluster {
            ClusterName      = 'web.contoso.com'
            InterfaceName    = 'NLB'
            ClusterPrimaryIP = '192.168.10.100'
            SubnetMask       = '255.255.255.0'
        }

        NlbClusterPortRule Http {
            InterfaceName = 'NLB'
            IPAddress     = '192.168.10.100'
            StartPort     = 80
            EndPort       = 80
            Protocol      = 'Tcp'
            Mode          = 'Multiple'
            Affinity      = 'None'
            DependsOn     = '[NlbClusterDeployment]WebCluster'
        }

        NlbClusterPortRule Https {
            InterfaceName = 'NLB'
            IPAddress     = '192.168.10.100'
            StartPort     = 443
            EndPort       = 443
            Protocol      = 'Tcp'
            Mode          = 'Multiple'
            Affinity      = 'Single'
            Timeout       = 30
            DependsOn     = '[NlbClusterDeployment]WebCluster'
        }
    }
}
```

### Example 3

This example shows how to remove the port rule that covers port 8080 for the
cluster IP address 192.168.10.100.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'NlbDsc'

    node localhost {

        NlbClusterPortRule RemoveAlternativeHttp {
            InterfaceName = 'NLB'
            IPAddress     = '192.168.10.100'
            StartPort     = 8080
            EndPort       = 8080
            Ensure        = 'Absent'
        }
    }
}
```

### Example 4

This example shows how to disable the port rule for port 8080 on all cluster
nodes. Existing connections are drained for at most 10 minutes before the rule
is disabled.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'NlbDsc'

    node localhost {

        NlbClusterPortRule AlternativeHttp {
            InterfaceName = 'NLB'
            IPAddress     = '192.168.10.100'
            StartPort     = 8080
            EndPort       = 8080
            Protocol      = 'Tcp'
            State         = 'Disabled'
            Drain         = $true
            DrainTimeout  = 10
        }
    }
}
```
