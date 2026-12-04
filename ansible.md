# ssh keys
copy ~/.ssh/id_ed25519.pub to target vm from Proxmox shell (~/.ssh/authorized_keys)

# Check connection
ansible docker -m ping

