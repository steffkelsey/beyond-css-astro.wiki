## What does this commit do?
Makes a Hero Block that is configurable by template to edit the title, subtitle, toggle extra large title, and toggle section padding. The subtitle is also wired to change color depending on if the page has a gradient or no.

## Create the Hero Block and schema

First, we will create the HerboBlock type in the data.ts file.
**`src/lib/tina/data.ts`**
```diff
...
   PageBlock,
  { __typename: 'PageBlocksDivider' }
>;
+export type HeroBlock = Extract<PageBlock, { __typename: 'PageBlocksHero' }>;

export type CmsConfigNav = NonNullable<NonNullable<CmsConfig['nav']>[number]>;
export type CmsConfigSocialLink = NonNullable<
...
```