**Nutshell :** To start a recording session you needs

1. one LinguaLibre user, 
2. one willing speaker, and 
3. a list of items to record with one item by line. One item can be any easy to read sign, word, sentence or paragraph. The most common use-case is to record a comprehensive words list for your target language.

After reading this page you will be able to create your own frequency list, clean and split into easy-to-handle files.

## Some context
**Priorities :** With limited recording abilities, it is better to use frequency list to record the most frequent words first. With unlimited recording abilities, the order doesn't matter much since we we assume that all the target words will eventually be recorded.

**Corpus'purpose :** As for language's learning, written transcripts of spoken language such as films' subtitles are known to be better materials (see [SUBTLEX studies](https://en.wikipedia.org/wiki/Word_lists_by_frequency#SUBTLEX_movement), 2007).
Other corpuses will also allows you to do a good work to provide audio recording.
For lexicographic purposes as Wiktionary, rare words are as interesting as frequent words, and the aim is to provide all items with their audio.

**Consistency :** It is best to provide consistent audio data, with same neutral or enhousiastic tone and same speaker.

**Lexicon range for learners :** For language learners and assuming learning via the most frequent words, a minimum vocabulary of 2000-2500 base-words is required to move the learner to autonomous level. Language teaching academics name this level the "threshold level". The [CEFR (Common European Framework of Reference for Languages: Learning, Teaching, Assessment)](https://en.wikipedia.org/wiki/Common_European_Framework_of_Reference_for_Languages) ([doc](https://rm.coe.int/1680459f97)), Chinese's HSK and some academic statements lead to the following relation between lexicon size, CEFR level and competence :

| Lexicon(*) | Levels | CEFR's descriptors |
| ------ | -- | ----------------------------- |
|    600 | A1 | "Basic user. Breakthrough or beginner". Survival communication, expressing basic needs.
|  1,200 | A2 | "Basic user. Waystage or elementary"
|  2,500 | B1 | "Independant user. Threshold or intermediate".
|  5,000 | B2 | "Independant user. Vantage or upper intermediate"
| 20,000 | C2 | "Mastery or proficiency". Native after graduation from highschool.

(*) : Assuming the most frequent word-families learnt first.

See also CEFR 5.2.1.1 : 

![](https://i.stack.imgur.com/1fLE2.png)

## Getting my corpus
#### Download corpuses
You can download available corpuses in your language or collect your own corpus via some datamining.
Corpuses are easily available for about 60 languages. 
Corpuses for rare language are likely missing, you will likely have to do some data mining.

Some research centers are curating the web to provide large corpuses to linguists and netizens alike.
* Jörg Tiedemann, 2009, [News from OPUS - A Collection of Multilingual Parallel Corpora with Tools and Interfaces](http://stp.lingfil.uu.se/~joerg/published/ranlp-V.pdf). In N. Nicolov and K. Bontcheva and G. Angelova and R. Mitkov (eds.) Recent Advances in Natural Language Processing (vol V), pages 237-248, John Benjamins, Amsterdam/Philadelphia
  * http://opus.lingfil.uu.se/OpenSubtitles2016.php

#### Datamining
When you have a solid corpus with 2 millions words, you can process it so you get a **words frequency list**.

For datamining, `Python` and other languages are your friends to gather data and/or process various those directories of files.

## From corpus to frequency data {item}{occurences}
#### Characters frequency (+sorted!)
```
$ grep -o '\S' myfile.txt | awk '{a[$1]++}END{for(k in a)print a[k],k}' | sort > myoutput.txt
```

#### Space-separated Words frequency (+sorted!):
```
$ grep -o '\w*' myfile.txt | awk '{a[$1]++}END{for(k in a)print a[k],k}' | sort > myoutput.txt
# or 
$ awk '{a[$1]++}END{for(k in a)print a[k],k}' RS=" |\n" myfile.txt | sort > myfileout.txt
```

#### On all .txt of a folder and its subfolders
```
find -iname '*.txt' -exec cat {} \; | grep -o '\w*' | awk '{a[$1]++}END{for(k in a)print a[k],k}' | sort > myfileout.txt
```

#### Output : myfileout.txt
```
39626 aš
35938 ir
33361 tai
28520 tu'21th
26213 kad'toto
...
```


## From frequency data to clean list of {item}s
Most sources provide wordlists with `<word> <number_of_apparitions>` such as : 

#### Input : frequency-list.txt
```
39626 aš
35938 ir
33361 tai
28520 tu'21th
26213 kad'toto
...
```

#### Command
To clean up, we recommend [sed](http://www.linuxcommand.org/man_pages/sed1.html)'s `-r` or `-E`: 
```
sed  -E 's/^[0-9]+ //g' frequency-list.txt > words-list.txt
```

#### Output : words-list.txt
```
aš
ir
tai
tu'21th
kad'toto
...
```
This final result is what you want for LinguaLibre.

## Splitting the file
Words-lists files generally are be over 10k lines long, thus not convenient to run recording sessions. Given 1000 recordings per hour via LinguaLibre and 3 hours sessions being quite good andintense, we recommend sub-files of : 
- 1000 lines, so you use 1, 2 or 3 files per session ;
- 3000 lines, so you use 1 file per session and kill it off like a warrior

See [How to split a large text file into smaller files with equal number of lines in terminal?](https://stackoverflow.com/a/2016918)
```
split -d -l 2000 FRA-mysource-words-list.txt  FRA-mysource-words-list-
```

```
    $ split --help
    Usage: split [OPTION] [INPUT [PREFIX]]
    Output fixed-size pieces of INPUT to PREFIXaa, PREFIXab, ...; default
    size is 1000 lines, and default PREFIX is `x'.  With no INPUT, or when INPUT
    is -, read standard input.
    
    Mandatory arguments to long options are mandatory for short options too.
      -a, --suffix-length=N   use suffixes of length N (default 2)
      -b, --bytes=SIZE        put SIZE bytes per output file
      -C, --line-bytes=SIZE   put at most SIZE bytes of lines per output file
      -d, --numeric-suffixes  use numeric suffixes instead of alphabetic
      -l, --lines=NUMBER      put NUMBER lines per output file
          --verbose           print a diagnostic to standard error just
                                before each output file is opened
          --help     display this help and exit
          --version  output version information and exit
```
<!-- 
[How to select range of line from file via terminal ?](https://stackoverflow.com/questions/83329/how-can-i-extract-a-predetermined-range-of-lines-from-a-text-file-on-unix)
```
sed -n 1,1999p words-list.txt > words-list-0001-1999.txt
```
-->

### Counting lines of a file
```
wc -l filename.txt       # -l : lines
```

### See sample of a file
```
head -n 50 filename.txt       # -n : number of line
```