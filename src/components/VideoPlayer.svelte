<script lang="ts">
   import "@videojs/html/video/player";
   import "@videojs/html/video/scaffold-skin";
   import "@videojs/html/media/vimeo-video";
</script>

<video-player>
   <video-scaffold-skin style="--media-accent-color: var(--pico-primary);">
      <vimeo-video src="https://vimeo.com/video/1258518574"></vimeo-video>
      <img slot="poster" alt="" />
   </video-scaffold-skin>
</video-player>

<style>
   video-scaffold-skin {
      display: block;
      aspect-ratio: 16 / 9;
      border-radius: 1pc;
      margin-top: 1.5pc;
      max-width: 700px;
      height: 90%;
      width: 100%;
   }
</style>
