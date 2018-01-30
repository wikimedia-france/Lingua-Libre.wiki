
Given an audio file Bazinga.mp3.

**HTML:**

<buton id="bazingaId">Bazinga</button>

**Javascript:**


$('.audio, .play').on('click', function() {  
   var sound = new Howl({ src: [ '/to/folder/bazing.mp3']});
   sound.play();
	console.log('.audio',zi);
});