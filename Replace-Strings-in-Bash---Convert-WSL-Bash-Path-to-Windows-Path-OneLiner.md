## Bash Path to Windows - One liner

Convert WSL (Windows Subsystem For Linux) to Windows Path (eg for Powershell -File on bash side)

```sh
BASEDIR=$(dirname $0)
echo "$BASEDIR" # /mnt/c/Users/mapoart/.nexssCli/bin

BASEDIR=${BASEDIR///mnt\/c/\C:}
echo "$BASEDIR" # C:/Users/mapoart/.nexssCli/bin

BASEDIR=${BASEDIR//\//\\}
echo "$BASEDIR" # C:\Users\mapoart\.nexssCli\bin
```