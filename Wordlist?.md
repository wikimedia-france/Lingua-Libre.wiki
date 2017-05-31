## Getting my corpus
#### Download or create ?
You can download available corpuses in your language or collect your own corpus via some datamining.
Corpuses are easily available for about 60 languages. 
Corpuses for rare language are likely missing, you will likely have to do some data mining.

For datamining, `Python` and other languages are your friends.
Written transcripts of spoken language such as films' subtitles are known to be better for language learning (see [SUBTLEX studies](https://en.wikipedia.org/wiki/Word_lists_by_frequency#SUBTLEX_movement)).
Other corpuses will also allows you to do a good work to provide audio recording.

When you have a solid corpus with 2 millions words, you can process it so you get a **words frequency list**.

#### Corpuses to download
Some research centers are curating the web to provide large corpuses to linguists and netizens alike.
* Jörg Tiedemann, 2009, [News from OPUS - A Collection of Multilingual Parallel Corpora with Tools and Interfaces](http://stp.lingfil.uu.se/~joerg/published/ranlp-V.pdf). In N. Nicolov and K. Bontcheva and G. Angelova and R. Mitkov (eds.) Recent Advances in Natural Language Processing (vol V), pages 237-248, John Benjamins, Amsterdam/Philadelphia
  * http://opus.lingfil.uu.se/OpenSubtitles2016.php



## From corpus to frequency data {item}{occurences}
#### Characters frequency (+sorted!)
```
$ grep -o '\S' myfile.txt | awk '{a[$1]++}END{for(k in a)print k,a[k]}' | sort > myoutput.txt
```

#### Space-separated Words frequency (+sorted!):
```
$ grep -o '\w*' myfile.txt | awk '{a[$1]++}END{for(k in a)print k,a[k]}' | sort > myoutput.txt
# or 
$ awk '{a[$1]++}END{for(k in a)print k,a[k]}' RS=" |\n" myfile.txt | sort > myfileout.txt
```

#### On all .txt of a folder and its subfolders
```
find -iname '*.txt' -exec cat {} \; | grep -o '\w*' | awk '{a[$1]++}END{for(k in a)print k,a[k]}' | sort > myfileout.txt
```

#### Output : myfileout.txt
```
aš 39626
ir 35938
tai 33361
tu 21th 28520
kad toto 26213
...
```


## Data cleanup to lists of {item}s
Most sources provide wordlists with `<word> <number_of_apparitions>` such as : 

#### Input : frequency-list.txt
```
aš 39626
ir 35938
tai 33361
tu 21th 28520
kad toto 26213
...
```

#### Command
To clean up, we recommend [sed](http://www.linuxcommand.org/man_pages/sed1.html)'s `-r` or `-E`: 
```
sed  -E 's/ [0-9]+$//g' frequency-list.txt > words-list.txt
```

#### Output : words-list.txt
```
aš
ir
tai
tu 21th
kad toto
...
```