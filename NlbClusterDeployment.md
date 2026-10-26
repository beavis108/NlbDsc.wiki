## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **ClusterName** | Key | System.String | Specifies the name of the NLB cluster (full Internet name). The name of an existing cluster is changed when it differs. |  |
| **InterfaceName** | Required | System.String | Specifies the name of the network interface on the cluster host to which NLB is bound, e.g. `Ethernet`. |  |
| **ClusterPrimaryIP** | Required | System.String | Specifies the primary IP address (virtual IP address) of the NLB cluster. The primary IP address of an existing cluster is changed when it differs. |  |
| **SubnetMask** | Required | System.String | Specifies the subnet mask of the primary IP address of the NLB cluster. |  |
| **HostName** | Write | System.String | Specifies the name of the cluster host on which the cluster is created. Defaults to the local node. |  |
| **OperationMode** | Write | System.String | Specifies the operation mode of the NLB cluster. Defaults to `Unicast`. | `Unicast`, `Multicast`, `IgmpMulticast` |
| **DedicatedIP** | Write | System.String | Specifies the dedicated IP address of the first node. Only used when the cluster is created. Defaults to the existing static IP address of the interface. |  |
| **DedicatedIPSubnetMask** | Write | System.String | Specifies the subnet mask of the dedicated IP address. Only used when the cluster is created. |  |
| **OverrideDhcp** | Write | System.Boolean | Specifies if the cluster may be created on an interface that uses DHCP. NLB then overwrites the DHCP setting of the interface. Defaults to `$false`. |  |
| **Ensure** | Write | System.String | Specifies if the NLB cluster should be present or absent. Defaults to `Present`. | `Present`, `Absent` |
| **FeatureInstalled** | Read | System.Boolean | Returns whether the Windows features `NLB` and `RSAT-NLB` are installed on the node. |  |
| **Nodes** | Read | System.String[] | Returns the names of the nodes that are members of the cluster. |  |
| **ClusterMacAddress** | Read | System.String | Returns the cluster MAC address reported by the local NLB driver. |  |

## Description

This resource is used to create, change or remove a Network Load Balancing
(NLB) cluster on the first cluster host.

When `Ensure` is `Present` and the Windows features `NLB` and `RSAT-NLB` are
not installed on the node, the resource installs them before the cluster is
created. A separate `WindowsFeature` resource is therefore not required. If the
feature installation requires a restart, the resource signals a restart to the
Local Configuration Manager (LCM) and creates the cluster in the next run.

Before the cluster is created, the network interface is verified with
`Get-NlbClusterNodeNetworkInterface`. Creating a cluster on an interface that
uses DHCP fails unless `OverrideDhcp` is `$true`.

The name, the operation mode and the primary IP address of an existing cluster
are changed when they differ from the configuration (`Set-NlbCluster`). A new
primary IP address replaces the current primary virtual IP address
(`Set-NlbClusterVip`) when the subnet mask stays the same, otherwise the new
address is added as virtual IP address, made the primary IP address and the
previous primary IP address is removed.

`DedicatedIP` and `DedicatedIPSubnetMask` are only used when the cluster is
created. To manage dedicated IP addresses afterwards use the resource
[NlbClusterNodeDip](NlbClusterNodeDip). Additional virtual IP addresses are
managed with the resource [NlbClusterVip](NlbClusterVip).

## Requirements

- Target machine must be running Windows Server 2012 or later.
- The network interface given in `InterfaceName` must exist and should have a
  static IP address.
- When `OperationMode` is `Unicast` the node should have a second network
  interface for management traffic, because in unicast mode the hosts in the
  cluster can not communicate with each other through the cluster interface.

## Known issues

- Changing `ClusterPrimaryIP` or `OperationMode` of a cluster in production
  interrupts the client connections while the cluster converges again.
- The subnet mask of the current primary IP address can not be changed in
  place. Use a different primary IP address or recreate the cluster.

All issues are not listed here, see [all open issues](https://github.development.tega.intranetbw.de/ChristophMeyer/NlbDsc/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+NlbClusterDeployment).

## Examples

### Example 1

This example shows how to create a new NLB cluster in unicast mode on the local
node. The Windows features NLB and RSAT-NLB are installed automatically when
they are missing.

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
            OperationMode    = 'Unicast'
            Ensure           = 'Present'
        }
    }
}
```

### Example 2

This example shows how to remove the NLB cluster that is bound to the interface
'NLB' of the local node.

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
            Ensure           = 'Absent'
        }
    }
}
```

### Example 3

This example shows a complete two node NLB cluster for a web farm. The first
node creates the cluster and configures the port rules, the second node waits
for the cluster and joins it. The default port rule (0 - 65535) is changed to
TCP 80 - 443 without client affinity.

```powershell
[System.Diagnostics.CodeAnalysis.SuppressMessageAttribute('PSUseDeclaredVarsMoreThanAssignments', '', Justification = 'The configuration data is passed to the configuration with -ConfigurationData.')]
param ()

$ConfigurationData = @{
    AllNodes = @(
        @{
            NodeName         = '*'
            ClusterName      = 'web.contoso.com'
            ClusterPrimaryIP = '192.168.10.100'
            SubnetMask       = '255.255.255.0'
            InterfaceName    = 'NLB'
            FirstNodeName    = 'web01.contoso.com'
        },
        @{
            NodeName = 'web01.contoso.com'
            Role     = 'FirstNode'
        },
        @{
            NodeName = 'web02.contoso.com'
            Role     = 'AdditionalNode'
        }
    )
}

configuration Example
{
    Import-DscResource -ModuleName 'PSDesiredStateConfiguration'
    Import-DscResource -ModuleName 'NlbDsc'

    node $AllNodes.Where{ $_.Role -eq 'FirstNode' }.NodeName {

        NlbClusterDeployment WebCluster {
            ClusterName      = $Node.ClusterName
            InterfaceName    = $Node.InterfaceName
            ClusterPrimaryIP = $Node.ClusterPrimaryIP
            SubnetMask       = $Node.SubnetMask
            OperationMode    = 'Multicast'
        }

        NlbClusterPortRule Web {
            InterfaceName = $Node.InterfaceName
            IPAddress     = 'All'
            StartPort     = 80
            EndPort       = 443
            Protocol      = 'Tcp'
            Mode          = 'Multiple'
            Affinity      = 'None'
            DependsOn     = '[NlbClusterDeployment]WebCluster'
        }
    }

    node $AllNodes.Where{ $_.Role -eq 'AdditionalNode' }.NodeName {

        WaitForAll WebCluster {
            ResourceName     = '[NlbClusterDeployment]WebCluster'
            NodeName         = $Node.FirstNodeName
            RetryIntervalSec = 30
            RetryCount       = 40
        }

        NlbClusterNode JoinWebCluster {
            NodeName          = $Node.NodeName
            NodeInterfaceName = $Node.InterfaceName
            HostName          = $Node.FirstNodeName
            InterfaceName     = $Node.InterfaceName
            DependsOn         = '[WaitForAll]WebCluster'
        }
    }
}
```

### Example 4

This example shows how to create an NLB cluster in IGMP multicast mode with an
explicit dedicated IP address for the first node. The interface uses DHCP, so
OverrideDhcp allows NLB to replace the DHCP setting.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'NlbDsc'

    node localhost {

        NlbClusterDeployment AppCluster {
            ClusterName           = 'app.contoso.com'
            InterfaceName         = 'NLB'
            ClusterPrimaryIP      = '192.168.20.100'
            SubnetMask            = '255.255.255.0'
            OperationMode         = 'IgmpMulticast'
            DedicatedIP           = '192.168.20.11'
            DedicatedIPSubnetMask = '255.255.255.0'
            OverrideDhcp          = $true
        }
    }
}
```
