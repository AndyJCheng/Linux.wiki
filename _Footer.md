1 sshpass -p 'my_pass_here' ssh aaronkilik@10.42.0.1 'df -h' 

2 export SSHPASS='my_pass_here'
  echo $SSHPASS
  sshpass -e ssh aaronkilik@10.42.0.1 'df -h' 

3 使用 -f 标志，并把密码放在一个文件中
  sshpass -f password_filename ssh aaronkilik@10.42.0.1 'df -h'

