# Requirements for bootstraping the cluster

## Ansible

The requirements for all Ansible playbooks are listed in [/meta/requirements.yaml](../ansible/meta/requirements.yaml). Install them using `ansible-galaxy`:

    ansible-galaxy install -r ansible/meta/requirements.yaml

### Secrets Automation with 1Password

## Proxmox

### VM Template

Since I use Ansible [to clone my VMs](../ansible/swarm/bootstrap/create-vms.yaml), we need to provide a VM template in Proxmox VE.

My VM template is based on [this guide](https://technotim.com/posts/cloud-init-cloud-image/) by Techno Tim.

As an image I currently use to newest version (as of January 2027, daily 20261212) of Ubuntu 26.04 LTS Resolute Raccoon in the amd64v3 version.

Therefor the template is created with these commands (run in root shell of Proxmox host):

    # download image
    wget https://cloud-images.ubuntu.com/resolute/current/resolute-server-cloudimg-amd64v3.img

    # create VM with 2 Cores / 2GB (not relevant, later changed with Ansible)
    qm create 9000 --memory 2048 --core 2 --name ubuntu-cloud-ansible --net0 virtio,bridge=vmbr0
    # import disk into vm
    qm disk import 9000 resolute-server-cloudimg-amd64v3.img local-lvm
    qm set 9000 --scsihw virtio-scsi-pci --scsi0 local-lvm:vm-9000-disk-0
    # add cloud init drive
    qm set 9000 --ide2 local-lvm:cloudinit
    # boot options
    qm set 9000 --boot c --bootdisk scsi0
    # add serial
    qm set 9000 --serial0 socket --vga serial0

    # convert to template
    qm template 9000

Now prepare the template

- set Processor to "host"
- resize disk in "Hardware", once by 0.5 and once by 124
- in "Cloud-Init":

        User: serveradmin
        Password: S3cure # please change me
        SSH public key: ssh-ed25519 # please change me

- hit "Regenerate Image"
- remove the Cloud-Init drive in "Hardware"
- in "Options":

        Start at Boot: yes
        QEMU Guest Agent: Enabled


## Start CI/CD pipeline with doco-cd

This repository uses [doco-cd](https://github.com/kimdre/doco-cd) for CD. To allow doco-cd to manage itself (and the rest), we need to boostrap it by starting doco-cd. 
This is done by usign the Ansible playbook [bootstrap-cd.yaml](../ansible/swarm/bootstrap/bootstrap-cd.yaml)