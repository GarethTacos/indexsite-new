<script>
import Hero from "$lib/Hero.svelte";
import Nav from "$lib/Nav.svelte";
import Posts from "$lib/Posts.svelte";
</script>
<Hero/>
<div id="content" style="text-align: center;">
<h2 style="font-size: 3em;">Status Update:</h2>
<Posts shortview="1"/>
<Nav/>
</div>

