# VM-templates

> HCP is being deprecated so the Vagrantfiles of this repo won't work anymore as there were using this hosting platform for the boxes.

This repo is used to store vagrantfiles with images from [vagrant public registry](https://portal.cloud.hashicorp.com/vagrant/discover)

## Prerequisites


1. [Install VirtualBox](https://www.virtualbox.org/wiki/Downloads) with a compatible version

2. [Install Vagrant](https://developer.hashicorp.com/vagrant/downloads)

3. (Optional) **On Windows**, ensure that Hyper-V is disabled:
   
   - Open a new PowerShell.
   
   - Run the following command:
     
     ```bash
     Disable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-All
     ```

## Usage

To create and start the VMs follow the instructions below:

1. Clone this repository and navigate to the distribution folder you want to create in your terminal.

2. Update the variables at the top of the Vagrantfile as needed

3. Run this command to create the VMs:
   
```bash
vagrant up
```

4. To connect via ssh to one of the VMs, you can type:

```bash
vagrant ssh slave-1
```

5. Then to delete all the created VMs type:

```bash
vagrant destroy -f
```
