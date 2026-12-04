# run on Debian 13 LXC

## update locale
apt update && apt install -y locales
sed -i 's/^# *en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen
locale-gen
update-locale LANG=en_US.UTF-8

(exit from ssh)

## Install ansible
sudo apt update && sudo apt install -y pipx
pipx install --include-deps ansible
pipx ensurepath

(exit from ssh)

ansible --version

## upgrade ansible (optional)
pipx upgrade ansible
pipx runpip ansible install --upgrade cryptography

## install git
apt install -y git
git config --global user.name ""
git config --global user.email ""

ssh-keygen -t ed25519 -C "ansible-ct900" -f ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub

(copy public key to GitHub: repo → Settings → Deploy keys → Add deploy key. Paste here public key. Don't check Allow write access, only for git pull)

# clone repo
git clone git@github.com:RifqiSah/homelab-ansible.git
cd homelab-ansible