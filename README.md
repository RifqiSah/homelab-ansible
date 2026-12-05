# Homelab Ansible

Ansible configuration and playbooks for managing the homelab infrastructure.

## Prerequisites

- A Debian 13 LXC to use as the Ansible control node.
- For another VM, you can use Ubuntu 26
- SSH access from the control node to the target VMs.
- A GitHub deploy key with read-only access to this repository.

## 1. Prepare the Ansible control node

Run these commands on the Debian 13 LXC.

### Configure locale

```bash
apt update
apt install -y locales

sed -i 's/^# *en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen
locale-gen
update-locale LANG=en_US.UTF-8
```

Log out of the SSH session and reconnect so the locale changes take effect.

### Install Ansible

Install `pipx`, then use it to install Ansible:

```bash
sudo apt update
sudo apt install -y pipx

pipx install --include-deps ansible
pipx ensurepath
```

Log out and reconnect, then verify the installation:

```bash
ansible --version
```

### Optional: upgrade Ansible

```bash
pipx upgrade ansible
pipx runpip ansible install --upgrade cryptography
```

## 2. Configure Git

Install Git and configure the commit identity:

```bash
sudo apt install -y git

git config --global user.name "<your-name>"
git config --global user.email "<your-email>"
```

Replace the placeholders with your name and email address.

## 3. Configure the GitHub deploy key

Generate an SSH key on the Ansible control node:

```bash
ssh-keygen -t ed25519 -C "ansible-ct900" -f ~/.ssh/id_ed25519
```

Display the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Add the public key to the GitHub repository:

1. Open the repository on GitHub.
2. Go to **Settings → Deploy keys → Add deploy key**.
3. Paste the contents of `~/.ssh/id_ed25519.pub`.
4. Leave **Allow write access** unchecked. The key is only needed to pull the repository.

## 4. Clone the repository

```bash
git clone git@github.com:RifqiSah/homelab-ansible.git
cd homelab-ansible
```

## 5. Configure SSH access to target hosts

Copy the control node's public key to each target VM's `~/.ssh/authorized_keys`.

The original setup uses the Proxmox shell to perform this step. Once the key is installed, Ansible should be able to connect to the target hosts over SSH.

## 6. Verify connectivity

Run the Ansible ping module against the `docker` inventory group:

```bash
ansible docker -m ping
```

A successful response should report `pong` for each reachable host.

## 7. Run playbooks

Run a playbook against all hosts in its configured group:

```bash
ansible-playbook playbooks/<name>.yml
```

Limit execution to a single host:

```bash
ansible-playbook playbooks/<name>.yml --limit forgejo
```

Limit execution to multiple hosts:

```bash
ansible-playbook playbooks/<name>.yml --limit forgejo,warp
```

### Dry run

Use `--check --diff` to simulate changes and show the differences without applying them:

```bash
ansible-playbook playbooks/<name>.yml --check --diff
```

Replace `<name>` with the playbook filename, without the `.yml` extension.
