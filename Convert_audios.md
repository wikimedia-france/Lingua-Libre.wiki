# How to convert large batch of audios ?

## Dependencies

    sudo apt-get install lame avconv
    man lame                           # then search for parameters via "/{param}". ex: /-m

## Technolecte
- `cbr`: constant bit rate.
- `abr`: average bit rate.
- `vbr`: ariable bit rate.
For more, see `man lame`.

## Helpers

    mkdir -p ./new/                     # create folder, if not existing (-p)
    file="./dir/audio-0a6f36g.flac"     # path to .flac file into varible "$file"
    avconv -i "$file" 2>&1              # print out metadata of $file, for some formats only

## Simple batch format conversion

    for file in ./flac/*.flac
    do
      key=$(basename "$file" .flac).mp3              # name of the file minus .flac, plus .mp3 
      lame --abr 24    -m m -h --resample 22.05 "$file" "./new/$key"
    done

## Metadata-based format conversion
This example works on SWAC recorder audio files having the `SWAC_TEXT` metadata field. Inspect your files metadata via `avconv` to know about your case. Use `sed` to find and extract the needed value into a variable. In this exemple, we assume a folder with file `audio-0a6f36g.flac` and metadata `SWAC_TEXT    : 很`.

    for file in ./flac/*.flac
      do
      key=$(avconv -i "$file" 2>&1 | sed -ne 's/.*SWAC_TEXT *: //p')
      lame --abr 24    -m m -h --resample 22.05 "$file" "./new-24k/cmn-$key.mp3"    # ex: cmn-很.mp3 (24k abr)
      lame --cbr -b 96 -m m -h --resample 22.05 "$file" "./new-96k/cmn-$key.mp3"    # ex: cmn-很.mp3 (96k cbr)
    done
