## 2017 Vienna Hackathon
### In Vienna
More have been achieved than I expected. The following people lead respective offensives upon the project :  
* **Shrinivasan** has made great progresses on the smart pipeline to send audio files to commons. This will be super useful. Thanks you ! :)
* **Pablo** did lot of maintenance and docker's set up to prepare better international collaboration. He benevolently tutored the Vienna dev team, technically on boarding Shrinivasan, Dafna, and Praveen. Thanks a lot to you Pablo :)
* **Dafna** worked on right-to-left languages, to revert the way it is read.
* **Praveen** started to learn and is interested in Telugu language.
* **Hugo** has increase awareness about the project.

<p align="center">
  <img width="400px" src="https://cloud.githubusercontent.com/assets/1420189/26642019/9b9a997a-462c-11e7-8149-57f8fa4efe04.jpg" alt="Schematic image"/>
</p>

### In Paris
The French team met up the following Tuesday evening to debrief and redirect our efforts. We are organizing so new comers can take the place they wish in the project.

* The **French dev team** (Nicolas, Lucas & others) recently has limited availability due to French legislative elections and recently moving into new job. They were cheerful to the news of new comers and are ready to give review, guidance, and to accept incoming pull requests in an agile way. Documentation for [audio denoising](../issues/29) is also available, it could be interesting for a possible telegram bot ;)
* The **administrative-communication team** (Remy, Hugo) will push for administrative issues, partnerships, and maintenance of the github's issues and wiki. 
* The **linguistic research team** (Hugo) pushed forward little researches in [corpus and frequency lists building, including shell script](../issues/4).
* A **recording team** is under construction. After a year of software engineering work, it is time for us to move on the ground (recording studios) and record huge words lists. An unofficial target is to record 30 to 50k audios before the Wikimania. This amount to 10 to 20 sessions of 3 hours.

<p align="center">
  <img width="400px" src="https://cloud.githubusercontent.com/assets/1420189/26643790/cf9a9da0-4632-11e7-85c9-7ad7cee4a0e3.jpg" alt="Schematic image"/>
</p>

### Redefining priorities
The following priorities have been defined and willfully agreed : 
* The migration from a French's one man project to an international, github based open source project is to pursue
* More recording must be done
* Wikimania and partnerships must be pursued.

On the coding sides check the [issues tagged as important](https://github.com/wikimedia-france/Lingua-Libre/labels/important) :
* [#13](https://github.com/wikimedia-france/Lingua-Libre/issues/13) UI in English
* [#33](https://github.com/wikimedia-france/Lingua-Libre/issues/33) LinguaLibre-to-Commons pipeline 
* [#2](https://github.com/wikimedia-france/Lingua-Libre/issues/2) Download serie of audios by click
* [#31](https://github.com/wikimedia-france/Lingua-Libre/issues/31) OATH login via Wikipedia accounts

Are the top priority for pre-Wikimania's sprint so we can sign collaborations with universities (#2), provide the tool to languages-lovers around the world (#13) and share LinguaLibre at the Wikimania (#33, #31).. :+1:

### Others
Please remember to join up the github and commit your improvements so we can review and integrate them to the online system (LinguaLibre.fr).

Above are also 2 nice photographs of the teams :D (please tell me if I must blur some faces)

Best regards and big thanks to you !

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

## 2017.07.17 meetup
**With** : Hugo, Nicolas.
**Actionables**
- Clarify missions : 
  - Nicolas = coding, technical presentations.
  - Lucas = outreach dialects, production langues de France.
  - Hugo = outreach i18n, github management.
  - Remi = outreach institutions, general presentations.
- (Again) COLLECT WORDLISTS now, so we can record tomorrow. See new git project.
- (Again) PRODUCE recordings now ! Especially langues de France.

**Put aside**
- Wikibase upgrade. Currently no manpower, nor time, nor money on it = pure dream.

## 2017.07.20 meetup
    Complete me !
**With** : Remy, Nicolas, Antoine, Hugo.
**Actionables**
- [#57](https://github.com/wikimedia-france/Lingua-Libre/issues/57) Grants: fill paperwork to obtain various external grants. See  (@Hugo, @Remi)
- [#4](https://github.com/wikimedia-france/Lingua-Libre/issues/4) WordsLists : [Lingua-Libre-Lists](https://github.com/hugolpz/Lingua-Libre-Lists), a repository to collect relevant wordslist to use LinguaLibre.fr onboarding, is under cristalisation. (@Hugo)
- (add key point of the meetup here)