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
 if { $hostname != "****" } {  
  ******  
 } else {  
  ******  
 }  
 expect eof    
 ./*.sh