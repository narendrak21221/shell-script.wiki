

cat uniquelist.sh
#!/bin/bash

cat $1 $2 | sort -u > output

chmod +x uniquelist.sh
./uniquelist.sh list1 list2

## you can rename output as your wish filename