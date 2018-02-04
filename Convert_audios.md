> Note: this hasn't been verified.

How to batch convert audios ?

```
for file in ./*.wav
do
  lame $file -b 16 -q 0 --resample 48000 $file.ogg    # not tested for the parameters -b -q -resample
done
```