## Recording session with Marin
As of June 7th, Marin and myself went to make some audio recording. We unfortunately bumped into 2 obstacles, which I report here so they serve as real use cases and we find ways to improve these aspects.

### Google Chrome
Chrome/Chromium is not supported by LinguaLibre.

### Certificate expired
Opening Firefox, we bumped into : 

> The certificate expired on 5 juin 2017 à 16:02. The current time is 7 juin 2017 à 21:08.

So I opened up an [/issues/43](../../issues/43).

Despite looking online and digging into Firefox's `about:preferences#security`, I was not able to bypass this security.

Marin was able to bypass.

+20mins.

### Hardware not recognized
On Marin's Windows 10, our external hardware (Focusrite, see [/README.md](../../README.md)) was not recognized. Lights are off.

The pilote are installed, the hardware's light turns on !

+15mins.

### Microphone works, but not in browser
We failled to solve this one.

+20mins.

### Proposal
We overall lost 2 human-hours on this, and more importantly failed to record, failed to onboard a willful contributor (Marin).

As both hardware and softwares (browsers, audio settings) compatibility is uncertain, it would be good to have a dedicated mini PC for the toolkit. EeePC-likes.

Note : Aside, we also spent 1 hours successfully gathering FRA (French) wordlist from a solid academic source. See  [/issues/4](../../issues/4).
