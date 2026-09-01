# sv 

> Everything you need to build a Svelte project, powered by [`sv`](https://github.com/sveltejs/cli).

wait you sure thats everything?

## Creating a project

> If you're seeing this, you've probably already done this step. Congrats!

yeah i made the project lol...

```sh
# create a new project in the current directory
npx sv create

# create a new project in my-app
npx sv create my-app
```

## Developing

> Once you've created a project and installed dependencies with `npm install` (or `pnpm install` or `yarn`), start a development server:

ummm actually I use deno.

```sh
deno run dev

# or start the server and open the app in a new browser tab
deno run dev -- --open
```

## Building

> To create a production version of your app:

again. deno.

```sh
deno run build
```

You can preview the production build with ~~`npm run preview`~~ `deno run preview`.

> To deploy your app, you may need to install an [adapter](https://svelte.dev/docs/kit/adapters) for your target environment.
