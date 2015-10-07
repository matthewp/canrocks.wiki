```shell
#!/bin/sh

if [ $# -eq 0 ]; then
  echo "Must provide a commit to update with."
  exit 1
fi

COMMIT=$1

DEST_DIR="/usr/home/canjs/www/canrocks"
ARCHIVE_DIR="/usr/home/canjs/www/old_canrocks"
GIT_URL="https://github.com/matthewp/canrocks.git"
BUILD_DIR="/tmp/$$"

git clone $GIT_URL $BUILD_DIR
cd $BUILD_DIR
git reset --hard $COMMIT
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

if [ -d "$ARCHIVE_DIR" ]; then
  rm -rf $ARCHIVE_DIR
fi

sudo service canrocks stop
mv $DEST_DIR $ARCHIVE_DIR
mv $BUILD_DIR $DEST_DIR
sudo service canrocks start
```