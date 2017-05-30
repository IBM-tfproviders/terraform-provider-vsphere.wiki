***

### vsphere_vds_portgroup Resource Definition

This resource can be used to add, update and delete Port Group resource to a given vDS.

    resource "vsphere_vds_portgroup" "NameOfResource" {
        portgroup_name = <"Port Group Name">
        vds_name = <"Virtual Distributed Switch Name">
        datacenter = <"Datacenter Name">
        description = <"Description of this Port Group">
        portgroup_type = <"Port Group Type">
        num_ports = <Number of ports in this Port Group>
        vlan {
            type = <"Type of VLAN being configured">
            vlan_id = <VLAN ID>
            vlan_range = <"Range of VLAN IDs">
        }
    }

***

### Defined attributes

* **portgroup_name** - (Mandatory) Name of the Port Group which is created.
* **vds_name** - (Mandatory) Name of a vSphere Distributed Switch.
* **datacenter** - (Optional) Name of a Datacenter in which the Distributed Switch present.
* **description** - (Optional) Description of the Port Group.
* **portgroup_type** - (Optional)Type of port binding. Supported values: `earlyBinding`, `lateBinding`, `ephemeral`. Default value `earlyBinding`.
* **num_ports** - (Optional) Number of ports supported by the Port Group. Default value 8.
* **vlan** - (Optional) Configures VLAN configuration of the Port Group.

The `vlan` block supports
* **type** - (Mandatory) Type of VLAN configuration. Supported values: `none`, `vlan`, `pvlan`, `trunking`. Default value `none`.
* **vlan_id** - (Optional) VLAN ID value. This attribute must be configured if `type` is `vlan`/`pvlan`.
* **vlan_range** - (Optional) Range of VLAN IDs. This attribute must be configured when `type` is `trunking`.

***

### Computed attributes

***

### Example

A basic Port Group.

    resource "vsphere_vds_portgroup" "pgOne" {
        portgroup_name = "pgOne"
        vds_name = "Example Distributed Switch"
        datacenter = "DC Networking"
        description = "Simple network without VLAN"
    }

A Port Group which supports VLAN tagging.

    resource "vsphere_vds_portgroup" "pgTwo" {
        portgroup_name = "VlanIdTest"
        vds_name = "Example Distributed Switch"
        datacenter = "DC Networking"
        description = "Network on VLAN34"
        portgroup_type = "earlyBinding"
        num_ports = 16
        vlan {
            type = "vlan"
            vlan_id = 34
        }
    }

A Port Group supports VLAN trunking.

    resource "vsphere_vds_portgroup" "pgThree" {
        portgroup_name = "VlanRangeTest"
        vds_name = "Example Distributed Switch"
        datacenter = "DC Networking"
        description = "Network supports VLAN range:1,10-30,40-50"
        vlan {
            type = "trunking"
            vlan_id = "1,10-30,40-50"
        }
    }

***
