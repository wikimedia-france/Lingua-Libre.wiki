
Given an audio file Bazinga.mp3.

**HTML:**

    <buton id="bazingaId" class="audio">Bazinga</button>

**Javascript:**

   $('.audio').on('click', function() {  
     var sound = new Howl({ src: [ '/to/folder/bazing.mp3']});
     sound.play();
   });