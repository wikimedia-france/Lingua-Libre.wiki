### What is SOX

- [SoX](https://linux.die.net/man/1/sox) - Sound eXchange, the Swiss Army knife of audio manipulation

### Create noise file from silence + room's noise

    # sox in.ext out.ext trim {start: s.ms} {duration: s.ms}
    sox audio.wav noise-audio.wav trim 0 0.300     
    # or :
    ffmpeg -i audio.wav -vn -ss 00:00:00 -t 00:00:00.300 noiseaud.wav
 
### Generate a noise profile in sox:

    sox noise-audio.wav -n noiseprof noise.prof

### Clean the noise from the audio

    sox audio.wav audio-clean.wav noisered noise.prof 0.21

According to source : 

> Change 0.21 to adjust the level of sensitivity in the sampling rates (I found 0.2-0.3 often provides best result).


### Manuals
**FFmpeg :**
  - **-ss:** the time offset from beginning. (`h:m:s.ms`).
   - **-t duration:** record or transcode duration seconds of audio/video.

### Sources
- [How to denoise with SOX ?](https://stackoverflow.com/questions/44159621/)
- [How To Do Noise Reduction Using ffmpeg And sox](http://www.zoharbabin.com/how-to-do-noise-reduction-using-ffmpeg-and-sox/)

### See also
- [How to batch split audio files wherever there is silence?](https://stackoverflow.com/questions/20014064/)