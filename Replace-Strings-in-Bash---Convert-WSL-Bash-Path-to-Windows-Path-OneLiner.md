```sh
BASEDIR=$(dirname $0)
echo "$BASEDIR" # /mnt/c/Users/mapoart/.nexssCli/bin

BASEDIR=${BASEDIR///mnt\/c/\C:}
echo "$BASEDIR" # C:/Users/mapoart/.nexssCli/bin

BASEDIR=${BASEDIR//\//\\}
echo "$BASEDIR" # C:\Users\mapoart\.nexssCli\bin
```