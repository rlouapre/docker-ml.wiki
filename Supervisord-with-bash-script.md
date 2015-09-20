/usr/bin/start-marklogic  
```
#! /usr/bin/env bash
set -eu

pidfile="/var/run/MarkLogic.pid"
command="/etc/rc.d/init.d/MarkLogic"

# Proxy signals
function kill_app(){
    $command stop
    exit 0 # exit okay
}
trap "kill_app" SIGINT SIGTERM

# Launch daemon
$command start
sleep 2

# Loop while the pidfile and the process exist
while [ -f $pidfile ] && kill -0 $(cat $pidfile) ; do
    sleep 0.5
done
exit 1000 # exit unexpected
```

/etc/supervisord.conf  
```
[supervisord]
nodaemon=true
[program:marklogic]
command=/usr/bin/start-marklogic
redirect_stderr=true
autorestart=true
startsecs=30
```