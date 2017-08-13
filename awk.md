awk 'NR==5{PRINT$2}' filename
linux lookup ip:
ifconfig | awk -F'[ :]+' 'NR==2 {print $4}'