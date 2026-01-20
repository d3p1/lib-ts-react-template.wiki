## Introduction

The main goal of this section is to explain how this template works under the hood. It details the different components involved and how they interact with each other.

## Vite as a build tool

By default, [Vite](https://vite.dev/) treats your project as an application and uses `<root>/index.html` as the entry point to generate an app bundle. However, this is not what we want here — we want [Vite](https://vite.dev/) to generate a library bundle.

Fortunately, [Vite provides a dedicated Library Mode for this purpose](https://vite.dev/guide/build#library-mode). By enabling it via the `build.lib` configuration option, we can instruct [Vite](https://vite.dev/) to bundle specific entry files.

In this template, we define [two library entry points](https://github.com/d3p1/lib-ts-react-template/blob/main/vite.config.ts#L17):

- `<root>/src/core/index.ts`: generates the vanilla (framework-agnostic) version of the library

- `<root>/src/react/index.ts`: generates the React-specific version of the library

These entry files should explicitly export every feature that you want to expose to consumers of your library.

> [!NOTE]
> One important thing to notice is how [Vite](https://vite.dev/) uses its `build.lib.entry` config because it is not correctly explained in the [official documentation](https://vite.dev/config/build-options#build-lib). The `build.lib.entry` keys define the path inside the output dir (in our case, `dist` - the default one) where the generated bundle from the value of each key will be placed. That is why we define [`core/index` and `react/index` as keys](https://github.com/d3p1/lib-ts-react-template/blob/main/vite.config.ts#L17), so that the bundles are generated in `<root>/dist/core/index.js` and `<root>/dist/react/index.js`, respectively. For instance, it was tried to use just [`core` and `react` for the entry keys](https://github.com/d3p1/lib-ts-react-template/blob/20ac9df5d8455b631d62b611e3095eb710a0e867/vite.config.ts#L17), but the generated files were `<root>/dist/core.js` and `<root>/dist/react.js`, respectively.

Additionally, to keep the library bundle as small as possible, we externalize dependencies that should not be bundled. In particular, we do not want to bundle `react` into the output. To achieve this, [dependencies such as `react` are listed in `build.rollupOptions.external`](https://github.com/d3p1/lib-ts-react-template/blob/main/vite.config.ts#L25), which tells [Rollup](https://rollupjs.org/) (and therefore [Vite](https://vite.dev/)) not to include them in the final bundle. These dependencies must also be [declared as `peerDependencies` in `package.json`](https://github.com/d3p1/lib-ts-react-template/blob/main/package.json#L74). This communicates to consumers that [they must provide these dependencies themselves for the library to function correctly](https://nodejs.org/en/blog/npm/peer-dependencies). Furthermore, the [same dependencies should also be listed under `devDependencies`](https://github.com/d3p1/lib-ts-react-template/blob/main/package.json#L65). In that way, you can use them during your development and are not installed as your package dependencies when a consumer installs your library.

Finally, to provide first-class [TypeScript](https://www.typescriptlang.org/) support, this template uses [`vite-plugin-dts`](https://www.npmjs.com/package/vite-plugin-dts) to generate `.d.ts` declaration files. We mostly follow the [recommended configuration](http://github.com/d3p1/lib-ts-react-template/blob/main/vite.config.ts#L32), with one important customization: [files inside the `dev/` directory are excluded](https://github.com/d3p1/lib-ts-react-template/blob/main/vite.config.ts#L33). This is necessary because [`tsconfig.app.json` includes that folder](https://github.com/d3p1/lib-ts-react-template/blob/main/tsconfig.app.json#L28) (so this directory that hosts the development site [can use TypeScript](https://www.typescriptlang.org/tsconfig/#include)), and without this exclusion, [`vite-plugin-dts`](https://www.npmjs.com/package/vite-plugin-dts) would also generate declaration files for development-only code.

> [!NOTE]
> It was added the [`rollup-preserve-directives`](https://www.npmjs.com/package/rollup-preserve-directives) plugin so the build does not eliminate the `'use client'` directive.

## Library public API via `package.json`

When running `npm run build`, [Vite](https://vite.dev/) generates the following relevant files (between others):

- `dist/core.js` and `dist/core/index.d.ts`

- `dist/react.js` and `dist/react/index.d.ts`

However, generating files is not enough — we must also define how consumers are allowed to import the library. Modern environments and bundlers rely on the [`exports` field in `package.json` to determine a package’s public API](https://nodejs.org/api/packages.html#package-entry-points).

The `exports` field maps import paths to actual files in your package. The special key `"."` represents the package root.

For example:

```json
{
  "name": "my-awesome-lib",
  "exports": {
    ".": "./index.js",
    "./submodule": "./src/submodule.js"
  }
}
```

This configuration allows:

```js
import lib from "my-awesome-lib" → resolves to ./index.js
import submodule from "my-awesome-lib/submodule" → resolves to ./src/submodule.js
```

In this template, we expose:

- The [vanilla version via `{lib-name}/core`](https://github.com/d3p1/lib-ts-react-template/blob/main/package.json#L11). As a result, `import lib from "{lib-name}/core"` provides the vanilla implementation

- The [React version via `{lib-name}/react`](https://github.com/d3p1/lib-ts-react-template/blob/main/package.json#L17). As a result, `import lib from "{lib-name}/react"` provides the React implementation

> [!NOTE]
> Each export entry also specifies its corresponding [TypeScript](https://www.typescriptlang.org/) declaration file using the `types` condition.

> [!NOTE]
> Make sure to export all relevant [TypeScript](https://www.typescriptlang.org/) types from `src/core/index.ts` and `src/react/index.ts`, so they are available to [TypeScript](https://www.typescriptlang.org/) consumers.

> [!NOTE]
> The `main` field also defines a package entry point, but when `exports` is present, it takes precedence in environments that support it. We still define [`main`](https://github.com/d3p1/lib-ts-react-template/blob/main/package.json#L7) and [`types`](https://github.com/d3p1/lib-ts-react-template/blob/main/package.json#L9) as a fallback for older tooling that does not yet support the `exports` field.

> [!NOTE]
> The `exports` field strictly defines your public API.
> In environments that support it, importing any path not listed in exports will result in an `ERR_PACKAGE_PATH_NOT_EXPORTED` error.
> By contrast, environments that rely only on `main` allow importing arbitrary internal files.

> [!NOTE]
> Other relevant `package.json` fields worth mentioning:
>
> - [`files`](https://docs.npmjs.com/cli/v11/configuring-npm/package-json#files): Controls which files are included when publishing to `npm`. In this template, only the [`dist/` directory is explicitly listed](https://github.com/d3p1/lib-ts-react-template/blob/main/package.json#L24). Files such as `README.md`, `LICENSE`, and `package.json` are always included automatically.
>
> - [`publishConfig`](https://docs.npmjs.com/cli/v11/configuring-npm/package-json#publishconfig): Defines publish-time settings. Scoped packages are private by default, so [we explicitly mark the package as public](https://github.com/d3p1/lib-ts-react-template/blob/main/package.json#L79) to avoid errors related to private packages.
>
> - [`private`](https://docs.npmjs.com/cli/v11/configuring-npm/package-json#private): When set to true, `npm` refuses to publish the package. That is why [we set it to `false` by default](https://github.com/d3p1/lib-ts-react-template/blob/main/package.json#L5).
>
> - [`prepublishOnly` script](https://github.com/d3p1/lib-ts-react-template/blob/main/package.json#L36): This command will be run always before `npm publish`. It installs dependencies and generates the bundle so it then can be published. In this way, we can avoid remembering to do these steps before each manual `npm publish`. However, this could cause some repeated steps in the [release workflow](https://github.com/d3p1/lib-ts-react-template/blob/main/.github/workflows/release.yml#L38), but it is considered that the gains are greater than the losses.

## Development

To provide a good development experience, this template includes a local development site located in the [dev/]() folder. Since [Vite serves all files under `<root>`](https://vite.dev/guide/build#multi-page-app), you can access it at:

- `http://localhost:5173/dev/`

Inside this development site, you can [install the local version of the library without publishing it by running `npm install ../`](https://docs.npmjs.com/creating-and-publishing-scoped-public-packages#testing-your-package) (remember to remove the sample dependency beforehand). 

This setup allows you to validate changes to the library in real time during development.

One important thing to notice is that every commit must follow this [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) format:

```
<type>(<scope>): <description> [<issue-number>]
```

This convention is required by the [release workflow](https://github.com/d3p1/lib-ts-react-template/blob/main/.github/workflows/release.yml), which analyzes commit messages to automatically determine version bumps and generate release notes.

> [!NOTE]
> This project uses [`husky`](https://typicode.github.io/husky/) and [`commitlint`](https://commitlint.js.org/) with a [custom configuration](https://github.com/d3p1/commitlint-config) to enforce this commit format.

## Demo

This template comes with a [starter demo page](https://github.com/d3p1/lib-ts-react-template/tree/main/www) that can be customized to showcase your library features. It is a [Next.js](https://nextjs.org/) app. The only important thing to highlight about this page is that it was necessary to customize the [`next.config.ts`](https://github.com/d3p1/lib-ts-react-template/blob/main/www/next.config.ts) to avoid the following warning:

```
⚠ Warning: Next.js inferred your workspace root, but it may not be correct.
 We detected multiple lockfiles and selected the directory of /home/node/app/package-lock.json as the root directory.
 To silence this warning, set `turbopack.root` in your Next.js config, or consider removing one of the lockfiles if it's not needed.
   See https://nextjs.org/docs/app/api-reference/config/next-config-js/turbopack#root-directory for more information.
 Detected additional lockfiles: 
   * /home/node/app/www/package-lock.json
``` 

To solve this, it was added the following setting (as it is explained in the [official docs](https://nextjs.org/docs/app/api-reference/config/next-config-js/turbopack#root-directory)):

```
turbopack: {
  root: __dirname,
},
```

## Ship

On every push, the [automated release workflow](https://github.com/d3p1/lib-ts-react-template/blob/main/.github/workflows/release.yml) is triggered.

It uses a [custom wrapper](https://github.com/d3p1/semantic-releasify) around [Semantic Release](https://github.com/semantic-release/semantic-release) to generate or update a `CHANGELOG.md`, create a GitHub release, and publish the package to `npm`.