Given files names such as `./{codeLang}-{word}-{speaker}-{id}.wav` such as `./cmn-quan3-LL12087.wav` :

    mkdir -p ./new                                # create dir
    for file in ./cmn-*.wav;
    do 
       key=$(basename "$file" | cut -d- -f3);     # using "-" as split, select field 2 : "quan3"
       cp "$file" ./new/cmn-"$key".wav;           # ./new/cmn-quan3.wav
    done