### update the pom version
find . -name 'pom.xml' -print0 | xargs -0 sed -i 's/1.0.0-RELEASE-6/1.0.0-SNAPSHOT-6/g'
### delete
ls /tmp | grep -E '^[0-9 | abefd]+' | xargs rm -rf
### look folder space
df -h | grep "/tmp"

SSH建立

ssh-keygen -t rsa

ssh-copy-id "-p 端口号 name@machine"

ping  www.baidu.com
-c ping的次数
-q 只显示结果