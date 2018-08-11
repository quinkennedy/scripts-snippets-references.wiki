#### shabang:
`#!/usr/bin/env bash`
`#!/usr/bin/env python`
etc...

#### rename a bunch of files:
(I will just copy/paste this into terminal, then edit the second line before pressing return)
```
I=0
for FILE in bg*; do cp $FILE bg_$I.png; I=`expr $I + 1`; done
```

#### send a udp message:
`echo 'disable' > /dev/udp/127.0.0.1/58390`
`echo [message] > /dev/[udp|tcp]/[target ip]/[port]`

#### listen for udp messages:
`nc -lu 58390`
I think there is a way to do this without `nc`, but I can't find it right now

#### nohup in a bash script:
`nohup [command + args] >>nohup.out 2>&1 &`

#### get script directory:
`DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" && pwd )"`

#### kill process by name without pkill/killall:
`ps -ef | grep [name] | grep -v grep | awk '{print $2}' | xargs kill -9`

#### see last shutdown/reboot
`who -b`
`last reboot | head -1`
`last shutdown | head -1`

#### write last command to file
`fc -ln -1 >> cmd.sh`

#### string reference:
http://tldp.org/LDP/abs/html/string-manipulation.html

#### array reference:
http://www.thegeekstuff.com/2010/06/bash-array-tutorial/