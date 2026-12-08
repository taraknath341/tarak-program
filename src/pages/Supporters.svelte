<script>
   import Card from "../components/common/Card.svelte";
</script>

{#snippet other()}
   <img src="https://taraknath341.codeberg.page/client_storage/svg/Sponsor-bro.svg" alt="Supporters" />
   <a href="https://taraknath341.codeberg.page/support-us" role="button">Become a Supporters</a>
{/snippet}

<main class="container">
   {#each supporters as { title, content, image, url }, i (i)}
      <Card {title} {content} {image} {url} />
   {/each}
   <hr />
   <Card {other} />
</main>

<style>
   main {
      text-align: center;
   }
</style>
