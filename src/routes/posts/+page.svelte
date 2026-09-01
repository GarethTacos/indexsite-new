<script>
import Hero from "$lib/Hero.svelte";
import Posts from "$lib/Posts.svelte";
import { base } from '$app/paths';
</script>
<Hero sub="View all of the useless things I write for no reason!11!!!"/>
<div id="content" style="text-align: center;">
	<h2 style="font-size: 3em;">All Posts:</h2>
    <!-- to work on scalability and bottom nav because uhh... will definitely lag if i dont segment all the posts lmao-->
    <Posts/>
	<a href="{base}" style="font-size: 2em;">Back</a>
</div>
