<script>
import {base} from "$app/paths";
export let shortview = 0;
</script>
<h2>Update 0.1.4-SV-BETA</h2>
	<h3 class="postsubheader">Written on 2026-12-11 21:14 +08</h3>
	<p>I have to discuss with myself on the purpose of this site and its future. <br/> Also the color menu will be completed by this update. Posts automation and revamp should also be complete. </p>

{#if shortview == 0}
<h2>Update 0.1.3-SV-BETA (Lazy Update Also no am never gonna escape Beta! TAKE THAT SENSIBLE SEMVERSIONING! AND ALSO HATRED FOR LONG TITLES!)...</h2>
	<h3 class="postsubheader">Written on 2026-05-07 21:14 +08</h3>
	<p>Site should be configurable via color preferences? <br/> Right now it is a simple light/dark toggle... Or at least what it aims to be. <br/> May consider adding color palette theming in the future...<br/> Also audio engine should be fixed. More tracks added as celebration!!! <br/> P.s. I hate school... so much... work... BAHHHHH</p>
<h2>Update 0.1.2-SV-BETA (Le Dark Update)...</h2>
	<h3 class="postsubheader">Written on 2026-04-02 22:29 +08</h3>
	<p>Am too tired. too Much schoolwork <br/> But dark theme! and basic scaffold for docustore and forums have been laid... <br/> may consider switching posts to a DB system or a compiler <br/> because am too lazy to write raw html with manual timestamps <br/> examinations coming again soon lulz</p>
    <h2>Update 0.1.1-SV-BETA...</h2>
	<h3 class="postsubheader">Written on 2025-09-25 21:05 +08</h3>
	<p>Audio infrastructure improved and mobile css was fixed...<br/> But examinations coming soon dammit.</p>

	<h2>Update 0.1.0-SV-BETA!</h2>
	<h3 class="postsubheader">Written on 2025-09-18 21:09 +08</h3>
	<p>Looked at my old codebase and was like... Hey this shit solid lmao
	<br/> das why itz back! with svelte now so i can SPA it.</p>
    <p><a href="{base}/postofficelolz">Click here if you are me and want to make more posts! lolz :3</a></p>
{:else}
    <a href="{base}/posts" style="font-size: 2em;">Click here to view more</a>
{/if}
