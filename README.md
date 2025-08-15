# Ansible Lab in Docker

This project sets up an **Ansible control node** and two **managed nodes** using Docker for testing and learning.

## Features
- Ubuntu-based containers
- Pre-installed Ansible on control node
- SSH setup for root login
- Inventory and example playbook included

## Usage
```bash
docker-compose up -d
docker exec -it ansible-control bash
ansible -i inventory.ini node_servers -m ping
