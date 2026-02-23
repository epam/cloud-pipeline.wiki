Install docker 20 on an outdated Amazon Linux 2
```
#!/bin/bash


CP_DOCKER_VERSION="${CP_DOCKER_VERSION:-20.10.24}"
CP_DOCKER_HOME="${CP_DOCKER_HOME:-/local/docker}"
GLOBAL_DISTRIBUTION_URL="https://cloud-pipeline-oss-builds.s3.us-east-1.amazonaws.com/"

_docker_url="${GLOBAL_DISTRIBUTION_URL}tools/docker/distr/linux/static/stable/x86_64/docker-${CP_DOCKER_VERSION}.tgz"

mkdir -p "$CP_DOCKER_HOME"
wget -O docker.tgz "$_docker_url"
tar --extract --file docker.tgz --strip-components 1 --directory "$CP_DOCKER_HOME"
rm -f docker.tgz

# Install docker-init
rm -rf /bin/docker-init
\cp "$CP_DOCKER_HOME/docker-init" /bin/docker-init

cat > /usr/lib/systemd/system/docker.service<<EOF
[Unit]
Description=Docker Application Container Engine
Documentation=https://docs.docker.com
After=network-online.target docker.socket firewalld.service containerd.service
Wants=network-online.target

[Service]
Type=notify
EnvironmentFile=-/etc/sysconfig/docker
EnvironmentFile=-/etc/sysconfig/docker-storage
EnvironmentFile=-/run/docker/runtimes.env
ExecStartPre=/bin/mkdir -p /run/docker
ExecStart=$CP_DOCKER_HOME/dockerd \$OPTIONS \$DOCKER_STORAGE_OPTIONS \$DOCKER_ADD_RUNTIMES
ExecReload=/bin/kill -s HUP \$MAINPID
LimitNOFILE=infinity
LimitNPROC=infinity
LimitCORE=infinity
TimeoutStartSec=0
Delegate=yes
KillMode=process
RestartSec=2
Restart=always
StartLimitBurst=3
StartLimitInterval=60s

[Install]
WantedBy=multi-user.target
EOF

mkdir -p /etc/sysconfig
mkdir -p /run/docker
cat >/etc/sysconfig/docker<<EOF
DAEMON_MAXFILES=1048576
OPTIONS="--default-ulimit nofile=65536:65536"
DAEMON_PIDFILE_TIMEOUT=10
PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:$CP_DOCKER_HOME"
EOF

cat >/etc/sysconfig/docker-storage<<'EOF'
DOCKER_STORAGE_OPTIONS=
EOF

cat >/etc/sysconfig/docker-storage-setup<<'EOF'
STORAGE_DRIVER=
EOF

cat >/run/docker/runtimes.env<<'EOF'
DOCKER_ADD_RUNTIMES=""
EOF


echo "PATH=$PATH:$CP_DOCKER_HOME" >> /root/.bashrc
export PATH="$PATH:$CP_DOCKER_HOME"

systemctl daemon-reload
```