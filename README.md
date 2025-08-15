Command 
docker compose up -d --build
docker exec -it ansible-control bash
After login to ansible-control
source /opt/ansible-venv/bin/activate
ansible -i inventory.ini node_servers -m ping
