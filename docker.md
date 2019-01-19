## install docker on centos7
yum install epel -release -y  
yum install epel - release -y  
yum install docker* -y  

sudo groupadd docker  
sudo gpasswd -a $USER docker  
systemctl start docker  

docker image inspect --format='{{.RepoTags}} {{.Id}} {{.Parent}}' $(docker image ls -q --filter since=id)   

