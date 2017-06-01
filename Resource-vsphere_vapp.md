## vsphere_vapp Resource Definition
This resource can be used to create and delete vApp in vSphere environment. Currently, creation of vApp happens by cloning an existing vApp only. 
`````
resource "vsphere_vapp" <"vApp resource name"> {
  name   = <"New vApp name">
  description = <"Description of this new vApp">
  datacenter = <"Datacenter name">
  cluster = <"Cluster name">
  folder = <"Folder name">
  datastore = <"Datastore name">
  resource_pool = <"Resource pool name">
  parent_vapp = <"parent vApp name">

  template_vapp {
      name = <"vApp to be cloned">
      disk_provisioning = <"Disk provisioning format">
      network_mapping {
          source_network_label = <"Source Network label">
          destination_network_label =<"Destination Network label">
      }
  }
}
`````

**Note**:
1. Since it is a cloned vApp, update operation is not supported.

## Attribute Definition
* **name** - (Mandatory) Name of the vApp which is being created.
* **description** - (Optional) Description of the new vApp.
* **datacenter** - (Optional) Name of the Datacenter in which to launch the vApp.
* **cluster** - (Optional) Name of the Cluster in which to launch the vApp.
* **folder** - (Optional) Name of the Folder under which vApp is created.
* **datastore** - (Optional) Datastore for all the VMs disk. Currently, datastore cluster does not work.
* **resource_pool** - (Optional) Name of the Resource Pool in which to launch the vApp.
* **parent_vapp** - (Optional) Name of the vApp under which new vApp is created.
* **template_vapp** - (Mandatory) Configures source vApp template properties.

The `template_vapp` block supports
* **name** - (Mandatory) Name of the source vApp/Template.
* **disk_provisioning** - (Optional) Disk format to store the virtual machine's virtual disk. Supported values: `sameAsSource`, `thick`, `thin`. Default value: `sameAsSource`.
* **network_mapping** - (Optional) Configures list of network mapping for cloning.

The `template_vapp/network_mapping` block supports
* **source_network_label** - (Mandatory) Name of network in origin vApp.
* **destination_network_label** - (Mandatory) Name of network in new vApp.

## Example

Create a vApp under the given Resource Pool and Folder
`````
resource "vsphere_vapp" "vAppRP" {
  name   = "cloned-vapp-under-resourse-pool"
  description = "Cloning vApp under a resource pool from Terraform"
  datacenter = "DC Networking"
  folder = "terraform/vapp"
  datastore = "datastore1"
  resource_pool = "terraform_pool"

  template_vapp {
      name = "test-vapp-1"
  }
}
`````

Create a vApp under the given Cluster
`````
resource "vsphere_vapp" "vAppCluster" {
  name   = "cloned-vapp-under-cluster"
  description = "Cloning vApp under a Cluster from Terraform"
  datacenter = "DC Networking"
  folder = "terraform/vapp"
  datastore = "datastore1"
  cluster = "vmware-vapp-2"

  template_vapp {
      name = "test-vapp-1"
      network_mapping {
          source_network_label = "external-net-410"
          destination_network_label = "external-net-411"
      }
  }
}
`````

Create a vApp under a vApp with full path
`````
resource "vsphere_vapp" "vAppNested" {
  name   = "cloned-vapp-under-full-path-vapp"
  description = "Cloning vApp from Terraform"
  datacenter = "DC Networking"
  datastore = "datastore1"
  parent_vapp = "terraform/vapp/parent-vapp"

  template_vapp {
      name = "test-vapp-1"
      disk_provisioning = "thick"
  }
}
`````