FROM ubuntu:latest

ENV DEBIAN_FRONTEND=noninteractive

# Install dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 python3-venv python3-pip sshpass openssh-client iputils-ping \
    && rm -rf /var/lib/apt/lists/*

# Create Python virtual environment for Ansible
RUN python3 -m venv /opt/ansible-venv
ENV PATH="/opt/ansible-venv/bin:$PATH"

# Install Ansible in the venv
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir ansible

# Set working directory
WORKDIR /ansible

# Keep container running
CMD ["tail", "-f", "/dev/null"]
