# apache  
1 yum install httpd  
2 systemctl start httpd  
3 设置开机启动，systemctl enable httpd  
4 vim /etc/httpd/conf/httpd.conf, 语法检查, apachectl configtest  
  a.替换默认页面， echo "this is new web path" > /var/www/index.html  
  b. 修改默认路径，DocumentRoot "/home/cheng/wwwroot"，<Directory "/home/cheng/wwwroot">， chmod -R 755 /home/cheng  




