<script>
import Hero from "$lib/Hero.svelte";
import {base} from "$app/paths";
</script>
<Hero sub="run python stupidly and fast!11! for free!11!"/>
<div id="content" style="text-align: center;">
	<h2 style="font-size: 3em;">Stupiderlab(formerly Dumfastpy)</h2>
	<p style="font-size: 2em;">Work in progress.<br/>to have basic compatibility with ipynb (upload/download)<br/>and to also have fs support (have to hack pyiodide to make sure it works)</p>
	<a href="{base}" style="font-size: 2em;">Back</a>
</div>
