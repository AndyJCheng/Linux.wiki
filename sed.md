sed  
cat test.txt   
bb  
dd  
ee  
ff  
sed -i '$!N;/\n.*ff/!P;D' test.txt(删除匹配行的上一行)  
sed -i '/bb/{n;d}' test.txt(删除匹配行的下一行)  