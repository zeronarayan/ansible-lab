FROM ubuntu:latest

ENV DEBIAN_FRONTEND=noninteractive

# Install SSH server and Python for Ansible modules
RUN apt-get update && apt-get install -y --no-install-recommends \
    openssh-server python3 iputils-ping \
    && rm -rf /var/lib/apt/lists/*

# Configure SSH
RUN mkdir /var/run/sshd && \
    echo 'root:root' | chpasswd && \
    sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config && \
    sed -i 's@session\s*required\s*pam_loginuid.so@session optional pam_loginuid.so@g' /etc/pam.d/sshd

# Keep container running with SSH
CMD ["/usr/sbin/sshd", "-D"]
