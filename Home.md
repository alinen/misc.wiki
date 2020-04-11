Welcome to the misc wiki!

How to use a git-hook to automatically create thumbnails:

1. Make sure [ImageMagick](https://www.imagemagick.org) is installed and run git from cygwin/unix system 
2. Put this script into .git/hooks/pre-commit

```
#! /usr/bin/bash

# Generate thumbnails
for entry in "media/hide/experiments/"*.png
do
  filename=$(basename "$entry")
  name=${filename%.*}
  ext=${filename##*.}
  ts=$(stat -c %Y $entry)
  target="media/"$ts""-""$name".thumbnail.png" 
  if [ -f "$target" ]
  then
     echo "$target"
  else
     echo "$target"
     convert $entry -thumbnail 500x64 -unsharp 0x.5 $target
  fi
done

for entry in "media/hide/experiments/"*.gif
do
  filename=$(basename "$entry")
  name=${filename%.*}
  ext=${filename##*.}
  ts=$(stat -c %Y $entry)
  target="media/"$ts""-""$name".thumbnail.gif" 
  if [ -f "$target" ]
  then
     echo "$target"
  else
     echo "$target"
     convert $entry -coalesce temporary.gif
     convert temporary.gif -thumbnail 500x64 $target
  fi  
done


ls -r media > media/screenshots.txt
git add media/screenshots.txt
echo "CREATE SCREENSHOT LIST"
```