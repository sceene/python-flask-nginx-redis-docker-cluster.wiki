#### Step 1 - Digital Ocean Set-up / Create Droplet
    One-click Apps | Docker 1.10.3 on 14.04
    512mb/1cpu
    Select region
    Choose a hostname

#### Step 2 - SSH into new droplet and change password (if key is not used)
    Droplet Name: docker-512mb-test
    IP Address: 162.243.141.82
    Username: root
    Password: d925afa13db0e4dc

#### Step 3 - Set-up new droplet
    apt-get update
    apt-get install build-essential git curl zip nano
    apt-get upgrade
    apt-get update --fix-missing

#### Step 4 - Basic Firewall Set-up
    ufw allow 22
    ufw allow 80
    ufw allow 443
    ufw allow in on docker0
    sed -i s/DEFAULT_FORWARD_POLICY=\"DROP\"/DEFAULT_FORWARD_POLICY=\"ACCEPT\"/ /etc/default/ufw
    ufw default deny incoming
    ufw default allow outgoing
    ufw enable
    ufw reload
    ufw status verbose
    iptables -t nat -A POSTROUTING ! -o docker0 -s 172.17.0.0/16 -j MASQUERADE

#### Step 5 - Set-up Docker Compose
    curl -L https://github.com/docker/compose/releases/download/1.5.2/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose
    chmod +x /usr/local/bin/docker-compose
    docker-compose --version

#### Step 6 - Set-up Docker Project
    cd /opt
    git clone https://github.com/sceene/python-flask-nginx-redis-docker-cluster.git .
    cd ./app
    docker-compose up

#### Step 7 - Test install
[http://162.243.141.82](http://162.243.141.82) See testing page for testing load balance

# DONE!