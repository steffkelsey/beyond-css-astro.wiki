After such hard work in the last commit, let's take a breather and do something easy.

## What does this commit do?
There is no styling for blockquotes when rendering with TinaMarkdown component and our current styles. This commit adds a style.

## Updating the styles

**`src/styles/pages/_articles.scss`**
```scss
@use '../abstracts' as *;

.full-article {
  font-size: $article-body-font-size-sm-screen;

  > blockquote {
    color: $color-neutral-300;
    font-size: 1.5em;
    max-width: 55%;
    line-height: 1.4;
    position: relative;
    margin-inline: auto;
    padding: 0.5rem;

    &::before,
    &::after {
      position: absolute;
      color: $color-neutral-100;
      font-size: 4em;
      width: 3rem;
      height: 3rem;
    }

    &:before {
      content: '“';
      left: -3rem;
      top: -3rem;
    }

    &:after {
      content: '”';
      right: -1rem;
      bottom: 2rem;
    }
  }

  strong {
...
```

Add a blockquote to any of the articles and see how it looks! This is unarguably nothing special to look at, just wanted to prove the concept. I would like it if there were some drop-in styles that cover every html type that is rendered by markdown. The TinaCMS and Astro [starter project](https://github.com/tinacms/tina-astro-starter) uses [Tailwind Typography](https://github.com/tailwindlabs/tailwindcss-typography) - it would be nice if there was a CSS version. Maybe I'll look ito [tw-prose](https://www.npmjs.com/package/tw-prose) in another PR.