```sh
BASEDIR=$(dirname $0)

echo "$BASEDIR" # /mnt/c/Users/mapoart/.nexssCli/bin
BASEDIR=${BASEDIR///mnt\/c/\c:} # replace here

echo "$BASEDIR" # BASEDIR=${BASEDIR///mnt\/c/\c:}
```