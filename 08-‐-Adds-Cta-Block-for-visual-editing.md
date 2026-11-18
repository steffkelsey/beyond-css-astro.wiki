The goal of the next few commits is to build up enough block to then replace the Home page with a content managed page that can be edited with the visual editor. As we add new Blocks, we will also test them with our showcase.mdx managed page.

## What does this commit do?

This commit creates a Block for the CTA, pretty much a light wrapper around the existing CallToAction astro component. And we will add that block to the `showcase.mdx` file so we can see it in action both rendered live and in the visual editor.

## Create the CTA Block

First, we have to create the CTA block and schema.

**`src/components/blocks/Cta.astro`**
```astro
---
import CallToAction from '../CallToAction.astro';
import type { CtaBlock } from '../../lib/tina/data';

interface Props {
  data: CtaBlock;
}
const { data } = Astro.props;
const type = data.width;
const hasType = type !== 'regular';
---

<section
  class:list={['container', data.withPadding && 'section']}
  data-type={hasType && type}
>
  <CallToAction withImage={data.withImage ? data.withImage : false} {data} />
</section>
```

**`src/components/blocks/cta.template.ts`**
```ts
import type { Template } from 'tinacms';

export const ctaBlockSchema: Template = {
  name: 'cta',
  label: 'CTA',
  fields: [
    { type: 'string', label: 'Title', name: 'title' },
    { type: 'string', label: 'Sub Title', name: 'subtitle' },
    {
      type: 'boolean',
      name: 'withImage',
      label: 'Show Background image',
      description: 'Use component style that includes a background image',
    },
    {
      type: 'boolean',
      name: 'withPadding',
      label: 'Toggle padding',
      description: 'Use section padding on top and bottom',
    },
    {
      type: 'string',
      name: 'width',
      label: 'Component width',
      description: 'Sets component width from full-bleed on down to narrow',
      options: [
        { label: 'Narrow', value: 'narrow' },
        { label: 'Regular', value: 'regular' },
        { label: 'Full-Bleed', value: 'full-bleed' },
      ],
    },
  ],
  ui: {
    defaultItem: {
      title: 'Want to get the latest insights on Travel Fun Food?',
      subtitle: "We promise, we won't spam you",
      withImage: true,
      withPadding: true,
      width: 'regular',
    },
  },
};
```

## Register the CTA Block with the Blocks component and lib/data.ts

**`src/lib/tina/data.ts`**
```diff
...
export const getAuthor = (slug: string) =>
- requestWithMetadata(client.queries.author({ relativePath: `${slug}.json` }), {
-   priority: 'primary',
- });
+ requestWithMetadata(client.queries.author({ relativePath: `${slug}.json` }));

export const getPage = (slug: string) =>
  requestWithMetadata(client.queries.page({ relativePath: `${slug}.mdx` }), {
...
export type PageBlock = NonNullable<NonNullable<CmsPage['blocks']>[number]>;
export type PageBlockTypename = PageBlock['__typename'];

+export type CtaBlock = Extract<PageBlock, { __typename: 'PageBlocksCta' }>;
export type DividerBlock = Extract<
  PageBlock,
  { __typename: 'PageBlocksDivider' }
...
```

**`src/components/blocks/Blocks.astro`**
```diff
...
import { tinaField } from '@tinacms/astro/tina-field';
import Divider from './Divider.astro';
import type { PageBlock } from '../../lib/tina/data';
+import Cta from './Cta.astro';

interface Props {
  data?: Array<PageBlock> | null;
...
  data?.map((block) => {
    const rendered = (() => {
      switch (block.__typename) {
        case 'PageBlocksCta':
          return <Cta data={block} />;
+       case 'PageBlocksDivider':
+         return <Divider data={block} />;
      }
...

```

