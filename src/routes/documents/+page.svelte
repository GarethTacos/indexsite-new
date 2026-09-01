<script>
import Hero from "$lib/Hero.svelte";
import { base } from '$app/paths';
</script>
<style>
/* custom style*/
#content {
    display: flex;
    flex-direction: column; /* Stacks items vertically */
    align-items: center;    /* Centers them horizontally */
    gap: 20px;              /* Sets a uniform distance between every element */
    padding: 40px;
}

.wonkzbar, button {
    display: block;
    width: 100%;
    max-width: 300px; /* Prevents them from stretching too wide */
}
/* Apply this to your existing styles */
.wonkzbar {
    margin-bottom: 15px; /* Spacing between inputs */
    display: block;      /* Ensures it takes up the full width/line */
    margin-left: auto;   /* Centers the block if not using flex */
    margin-right: auto;
}

.login-group {
    margin: 30px 0;      /* Heavy spacing above and below the login section */
}

.back-link {
    display: inline-block;
    margin-top: 20px;
    text-decoration: none;
    color: #666;
}
</style>
<Hero sub="Literally academics."/>

<div id="content" style="text-align: center;">
	<h2 style="font-size: 3em;">Documents</h2>
	<p style="font-size: 2em;">Just some Notes. You probably Shouldn't Look. <br/> And Also it's password Locked. Frick you, Lomend</p>
    <input type="text" class="wonkzbar" placeholder="username">
    <input type="text" class="wonkzbar" placeholder="Password">
    <button>Enter db</button>
	<a href="{base}" style="font-size: 2em;">Back</a>
</div>
