```shell
#!/bin/sh

# PROVIDE: canrocks
# REQUIRE: LOGIN NETWORKING
 
. /etc/rc.subr
 
name="canrocks"
rcvar=`set_rcvar`
main="/home/canrocks/www/canrocks/lib/main"
pidfile="/var/run/canrocks.pid"

canrocks_user="canrocks"
start_cmd="${name}_start"
stop_cmd="${name}_stop"

canrocks_start() {
  COUCHUSER=username COUCHPASS=password NODE_ENV=production /usr/sbin/daemon -f -p $pidfile -u $canrocks_user node $main
}

canrocks_stop() {
  if [ ! -f $pidfile ]
    then
      echo "It appears canrocks is not running."
    else
      echo -n "Stopping services: canrocks"
      kill `cat $pidfile`
      echo "."
    fi
}

load_rc_config $name
 
run_rc_command "$1"
```