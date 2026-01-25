FROM ubuntu:24.04
RUN userdel -r ubuntu

ARG HOST_UID="1000"
ARG HOST_GID="1000"
ARG HOST_USERNAME="user"

ENV WORKSPACE=/home/${HOST_USERNAME}/Workspace
ENV TC_HOME=${WORKSPACE}/qt_dev

RUN apt-get update \
    && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends \
        openssh-server \
        sudo \
        vim \
        nano \
        git \
        cmake \
        make \
        gcc-arm-linux-gnueabi \
        g++-arm-linux-gnueabi \
        gcc \
        g++ \
        gdb \
		python3 \
		python3-pip \
		python3-venv \
		python3-dev \
		build-essential \
		clang-format \
		clang-tidy \
		cppcheck \
		yamllint \
		cmake-format \
    && apt-get autoremove -y \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

RUN python3 -m venv /opt/venv
ENV PATH="/opt/venv/bin:${PATH}"
RUN /opt/venv/bin/pip install pre-commit

RUN mkdir /var/run/sshd && \
	sed 's@session\s*required\s*pam_loginuid.so@session optional pam_loginuid.so@g' -i /etc/pam.d/sshd && \
    echo "export VISIBLE=now" >> /etc/profile

RUN groupadd -g ${HOST_GID} ${HOST_USERNAME} && \
	useradd -m -d /home/${HOST_USERNAME} -s /bin/bash -g ${HOST_GID} -G sudo -u ${HOST_UID} ${HOST_USERNAME} && \
    echo "${HOST_USERNAME}:123" | chpasswd

RUN mkdir $WORKSPACE

EXPOSE 22

CMD ["/usr/sbin/sshd", "-D"]
