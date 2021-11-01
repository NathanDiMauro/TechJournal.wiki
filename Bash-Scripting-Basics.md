* Scripts start with #!/bin/bash
* ```chmod 744 scriptName.sh``` or ```bash scriptName.sh``` to run
* set variable ```hello=$(echo hello world)```
* for loop
```
for i in $(seq 1 10)
do 
  echo num:$i
done
```
* Grep is god!
```
for i in $(seq 1 10)
do
  ping 192.168.4.$1 -c 1 | grep -B1 "1 rec"
done
```
-Bi grabs the last i number of lines as well as the current line