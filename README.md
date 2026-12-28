# tw-merge

> [!WARNING]
> **Use [tailwind-merge](https://github.com/dcastil/tailwind-merge) instead.** This is an unfinished experiment from 2023, and it is not maintained.

If you installed `tw-merge` by mistake, or because of an old snippet, switching is one command. The import has the same name:

```sh
npm uninstall tw-merge
npm install tailwind-merge
```

```diff
- import { twMerge } from "tw-merge";
+ import { twMerge } from "tailwind-merge";
```

## Why you should switch

- `tw-merge` only reads its first argument. In `twMerge("p-3", className)`, `className` is ignored.
- It doesn't know Tailwind CSS 4, and can remove classes that don't conflict. For example, `text-white text-shadow-lg` loses `text-white`.

## What it was

A fork of [tailwind-merge](https://github.com/dcastil/tailwind-merge) that explored how small a Tailwind class merger could be. The idea continues in [pico-cn](https://github.com/DaniGuardiola/pico-cn), which is also experimental.
