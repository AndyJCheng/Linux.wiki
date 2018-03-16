　#!/usr/bin/expect  
　set timeout 10  
　set username [lindex $argv 0]  
　set password [lindex $argv 1]  
　set hostname [lindex $argv 2]  
　spawn ssh-copy-id -i .ssh/id_rsa.pub $username@$hostname   
　expect "yes/no"  
　send "yes\r"  
　expect "password:"  
　send "$password\r" 
 　if { $hostname != "hkg3vl5593s.hk.hsbc" } {
  send "scp /appvol/WLP85/$instance/logs/camel.route.log u43992068@hkl104311.hk.hsbc:/tmp/logs\r";
} else {
  send "scp /opt/IBM/WLP85/usr/servers/$instance/logs/camel.route.log u43992068@hkl104311.hk.hsbc:/tmp/logs\r";
}
　expect eof  
  ./*.sh