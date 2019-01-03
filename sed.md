sed  
cat test.txt   
bb  
dd  
ee  
ff  
sed -i '$!N;/\n.*ff/!P;D' test.txt(删除匹配行的上一行)  
sed -i '/bb/{n;d}' test.txt(删除匹配行的下一行)  
sed -i '/bb/iaa' test.txt(匹配行前加一行)  
sed -i '/bb/acc' test.txt(匹配行后加一行)  