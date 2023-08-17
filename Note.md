Note
```
# docker build --build-arg USER=ubuntu --build-arg PASSWORD=ubuntu -t ryanc/ubuntu .
# docker run -it --rm -p 2222:22 --user ryanc
# https://code-maven.com/docker-as-regular-user-and-as-root

FROM ubuntu:latest
# Use bash in this dockerfile
SHELL ["/bin/bash", "-c"]

ARG DEBIAN_FRONTEND=noninteractive
ARG USER=${USER:-ubuntu}
ARG PASSWORD=${PASSWORD:-ubuntu}

ENV SHELL /bin/bash
ENV TZ=Asia/Seoul
ENV USER=${USER}
ENV PASSWORD=${PASSWORD}

RUN apt update && apt install -y sudo less zsh vim git openssh-server curl net-tools &&\
    apt -y autoremove
RUN useradd -u 1000 -m -s /usr/bin/bash $USER && \
    usermod -aG sudo $USER && \
    touch /etc/sudoers && \
    echo "$USER ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers && \
    echo "$USER:$PASSWORD" | chpasswd && \
    mkdir -p /run/sshd && \
    ssh-keygen -A
RUN echo 'export PS1="\[\e]0;\u@\h(docker): \w\a\]${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h(docker)\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ "' | tee -a ~/.bashrc && \
    sed -i 's/#PermitRootLogin/PermitRootLogin no #/g' /etc/ssh/sshd_config && \
    sed -i 's/#PasswordAuthentication/PasswordAuthentication yes #/g' /etc/ssh/sshd_config

EXPOSE 22

CMD ["/usr/sbin/sshd", "-D"]

# docker compose -p ryanc build

version: '3.8'
services:
  ubuntu-sshd:
    container_name: ubuntu-sshd
    hostname: ubuntu # hostname seen inside the docker
    build:
      context: .
      dockerfile: Dockerfile
      args:
        - USER=ryanc
        - PASSWORD=ubuntu
    ports:
      - "2222:22"

```
