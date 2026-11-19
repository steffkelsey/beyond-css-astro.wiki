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
## Add the CTA block schema to the Page Collection
**`tina/collections/page.ts`**
```diff
import type { Collection } from 'tinacms';
+import { ctaBlockSchema } from '../../src/components/blocks/cta.template';
import { dividerBlockSchema } from '../../src/components/blocks/divider.template';

export const PageCollection: Collection = {
..
      description:
        'The visible content of the page. When the page starts with a Hero block, its Headline is the main on-page heading — edit that to change what visitors see at the top.',
      ui: { visualSelector: true },
-     templates: [dividerBlockSchema],
+     templates: [ctaBlockSchema, dividerBlockSchema],
    },
  ],
  defaultItem: () => {
...
```

## Register the CTA Block with the Blocks component and lib/data.ts
We have to add the CTA Block to the Blocks component so it can be rendered when appearing in the data for one of the Pages in the Page Collection.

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

And then we need to add the CtaBlock type to the TinaCMS data file with the other helpers. We actually referenced this type in the CtaBlock.astro component at the top. 
**`src/lib/tina/data.ts`**
```diff
...
...
export type PageBlock = NonNullable<NonNullable<CmsPage['blocks']>[number]>;
export type PageBlockTypename = PageBlock['__typename'];

+export type CtaBlock = Extract<PageBlock, { __typename: 'PageBlocksCta' }>;
export type DividerBlock = Extract<
  PageBlock,
  { __typename: 'PageBlocksDivider' }
...
```
## Add it to showcase page
I added two new blocks that use the _cta template into the showcase page, one wide with gradient background and one narrow with plain background.

**`src/content/pages/showcase.mdx`**
```diff
---
seoTitle: Showcase
withGradient: true
blocks:
+ - title: Want to get the latest insights on Travel Fun Food?
+   subtitle: "We promise, we won't spam you"
+   withImage: true
+   withPadding: true
+   width: regular
+   _template: cta
  - withPadding: true
    _template: divider
+ - title: Food fun and whatever?
+   subtitle: I gave away all your hats
+   withImage: false
+   withPadding: true
+   width: narrow
+   _template: cta
---
```

## Changes to CallToAction component and cleanup
We need to make a couple of changes to the CallToAction astro component in order to render the new shape of the data and keep it backward compatible with the legacy pages. We replaced the hardcoded values with sane defaults. And added a typed interface for the props.

**`src/components/CallToAction.astro`**
```diff
---
import Button from './Button.astro';
-const { withImage } = Astro.props;
+import { tinaField } from '@tinacms/astro/tina-field';
+import type { CtaBlock } from '../lib/tina/data';

+interface Props {
+  data?: CtaBlock;
+  withImage?: boolean | false;
+}
+const { data, withImage } = Astro.props;
---

<div class="cta" data-type={withImage && 'image'}>
- <h2 class="heading-2">Want to get the latest insights on Travel Fun Food?</h2>
- <p>We promise, we won't spam you</p>
+ <h2 class="heading-2" data-tina-field={tinaField(data, 'title')}>
+   {
+     (data?.title && data?.title) ||
+       'Want to get the latest insights on Travel Fun Food?'
+   }
+ </h2>
+ <p data-tina-field={tinaField(data, 'subtitle')}>
+   {(data?.subtitle && data?.subtitle) || "We promise, we won't spam you"}
+ </p>
  <form action="POST" class="subscribe-form">
    <label class="visually-hidden" for="email">Email:</label>
    <input type="email" name="email" placeholder="Email" />
...
    }

    .subscribe-form {
+     display: flex;
+     gap: 1rem;
      /* @link https://utopia.fyi/clamp/calculator?a=360,768,18—40 */
      margin-block-start: clamp(1.125rem, -0.0882rem + 5.3922vw, 2.5rem);
      flex-wrap: wrap;
...
      }
    }
  }
-
- .subscribe-form {
-   display: flex;
-   gap: 1rem;
- }
</style>
```

We have a little bit of cleanup in the legacy pages that use this component and then we have it done.  

**`src/pages/about.astro`**
```diff
...
        touch of spontaneity to our journeys. Let's make Travel Fun Food not
        just a blog but a shared experience of discovery.
      </p>
+   </section>

+   <section class="container" data-type="narrow">
      <CallToAction />
    </section>
...
```

**`src/pages/contact.astro`**
```diff
...
       Whether it's through email, social media, or in person, let's make the
        journey of exploration and discovery even more enjoyable.
      </p>
+   </section>
+
+   <section class="container" data-type="narrow">
      <CallToAction />
    </section>
...
```
