# ssh keys
copy ~/.ssh/id_ed25519.pub to target vm from Proxmox shell (~/.ssh/authorized_keys)

# Check connection
ansible docker -m ping

# start
ansible-playbook playbooks/docker.yml                       # all host in group
ansible-playbook playbooks/docker.yml --limit forgejo       # one host
ansible-playbook playbooks/docker.yml --limit forgejo,warp  # some host
ansible-playbook playbooks/docker.yml --check --diff        # simulation, don't change anythings