> Note: this hasn't been verified.

# How to convert large batch of audios ?
This is presented for shell users, based on Linux Ubuntu, a very common OS for developers.

## Dependencies

    sudo apt-get install lame avconv
    man lame                           # then search for parameters via "/{param}". ex: /-m

## Helpers
Create receiving dir :

    mkdir -p ./new/                     # create folder, if not existing (-p)

Print .flac's metadata : 

    file="./dir/audio-0a6f36g.flac"     # path to .flac file into varible "$file"
    avconv -i "$file" 2>&1              # print out metadata of $file

## Simple batch format conversion

    for file in ./flac/*.flac
    do
      key=$(basename "$file" .flac).mp3              # name of the file minus .flac, plus .mp3 
      lame --abr 12    -m m -h --resample 22.05 "$file" "./new/$key"
      lame --abr 24    -m m -h --resample 22.05 "$file" "./new/$key"
    done

## Metadata-based format conversion
This example works on SWAC recorder audio files having the `SWAC_TEXT` metadata field. Inspect your files metadata via `avconv` to know about your case. Use `sed` to find and extract the needed value into a variable.

    ## from "audio-0a6f36g.flac" with human readable metadata, to well-named *.mp3
    for file in ./flac/*.flac`
      do
      key=$(avconv -i "$file" 2>&1 | sed -ne 's/.*SWAC_TEXT *: //p')
      lame --abr 24    -m m -h --resample 22.05 "$file" "./new/cmn-$key-24k.mp3"
      lame --cbr -b 96 -m m -h --resample 22.05 "$file" "./new/cmn-$key-96k.mp3"
    done
