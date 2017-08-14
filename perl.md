从xml文件中获取值
per -n -e'/version>([^<]*)/ && print "$1\n"' | head -1