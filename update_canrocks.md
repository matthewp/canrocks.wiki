```
#!/bin/sh

DEST_DIR="/home/canrocksuser/www/canrocks"
GIT_URL="https://github.com/matthewp/canrocks.git"
BUILD_DIR="/tmp/$$"

git clone $GIT_URL $BUILD_DIR
cd $BUILD_DIR
npm install

if [ "$?" -ne "0" ]; then
  echo "Sorry, npm install failed with an exit code of $?"
  exit 1
fi

node build

if [ "$?" -ne "0" ]; then
  echo "Building failed with an exit code of $?"
  exit 1
fi

mv $BUILD_DIR $DEST_DIR
```