<script>
   import { IconHome, IconInfoCircle, IconVideo, IconUserCode, IconHeartHandshake } from "@tabler/icons-svelte-runes";
</script>

<header class="container">
   <nav>
      <ul>
         <li>
            <img src="https://taraknath341.codeberg.page/client_storage/logo.svg" alt="logo" />
         </li>
      </ul>
      <ul>
         <li>
            <a href="/#/" data-tooltip="Home" data-placement="bottom">
               <IconHome stroke={2} size={28} />
            </a>
         </li>
         <li>
            <a href="/#/about" data-tooltip="About" data-placement="bottom">
               <IconInfoCircle stroke={2} size={28} />
            </a>
         </li>
         <li>
            <a href="/#/video" data-tooltip="Video" data-placement="bottom">
               <IconVideo stroke={2} size={28} />
            </a>
         </li>
         <li>
            <a href="https://taraknath341.github.io" data-tooltip="Founder Info" data-placement="bottom">
               <IconUserCode stroke={2} size={28} />
            </a>
         </li>
         <li>
            <a href="/#/supporters" data-tooltip="Supporters" data-placement="left">
               <IconHeartHandshake stroke={2} size={28} />
            </a>
         </li>
      </ul>
   </nav>
</header>

<style>
   header {
      position: sticky;
      top: 0;
      background: color-mix(in srgb, var(--pico-background-color) 70%, #00000000);
      backdrop-filter: blur(6px);
      z-index: 2;
   }
   img {
      box-shadow: 0px 0pc 1pc var(--pico-primary);
      border-radius: 6px;
      height: 2pc;
   }
</style>
