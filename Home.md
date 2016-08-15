# INSTALLATION ON MAC

- Install docker toolbox
```
brew cask install dockertoolbox
```

- Create docker machine
```
docker-machine create -d virtualbox trocafone-dev
```

- Set up docker environment
```
eval $(docker-machine env trocafone-dev)
```

- Configure docker machine to use NFS
```
curl -s https://raw.githubusercontent.com/adlogix/docker-machine-nfs/master/docker-machine-nfs.sh |
sudo tee /usr/local/bin/docker-machine-nfs > /dev/null && \
sudo chmod +x /usr/local/bin/docker-machine-nfs
```
```
docker-machine-nfs trocafone-dev --nfs-config="-alldirs -maproot=0" -f
```

- Clone repos
```
git clone git@github.com:trocafone/trocafone-docker.git
```

- Install Trocafone env
```
cd trocafone-docker
cp docker-composer.yml.example docker-composer.yml
./trocafone install -i
```

- Configure hosts file
```
sudo bash -c "echo $(docker-machine ip trocafone-dev) payment.trocafone.local partner.trocafone.local trocafone.local database.trocafone.local redis.trocafone.local solr.trocafone.local www.trocafone.local logistics.trocafone.local billing.trocafone.local >> /etc/hosts"
```

- Troubleshoot

Puede pasar que se levante la máquina de docker en una red y luego se cambie a otra. Esto genera que docker no pueda conectarse con internet.
**Solución**: restartear la máquina de docker
```
docker-machine restart trocafone-dev
```
```
eval $(docker-machine env trocafone-dev)
```

