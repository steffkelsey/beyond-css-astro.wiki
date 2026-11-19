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

Next, we create the Hero Block component. I added a withAccent prop that controls the color of the subtitle and that is independent of the data of type HeroBlock. It needed to be teased out since we want withAccent to depend on if a Page has the withGradient prop set on it. We will need to alter some of the parent components later to pass that data through to here.

**`src/components/blocks/Hero.astro`**
```astro
---
import type { HeroBlock } from '../../lib/tina/data';
import { tinaField } from '@tinacms/astro/tina-field';

interface Props {
  data: HeroBlock;
  withAccent?: boolean | false;
}
const { data, withAccent = false } = Astro.props;
const type = data.width;
const hasType = type !== 'regular';
const showSubtitle = data.subtitle ?? '' === '';
---

<section
  class:list={['hero | container flow', data.withPadding && 'section']}
  data-type={hasType && type}
>
  <h1
    class={(data.extraLargeTitle && 'heading-1') || 'heading-2'}
    data-tina-field={tinaField(data, 'title')}
    style="white-space: pre-line;"
  >
    {data.title}
  </h1>
  {
    showSubtitle && (
      <p
        class:list={['sub-heading-1', withAccent && 'clr-primary-400']}
        data-tina-field={tinaField(data, 'subtitle')}
        style="white-space: pre-line;"
      >
        {data.subtitle}
      </p>
    )
  }
</section>

<style lang="scss">
  @use '../../styles/abstracts' as *;

  .hero {
    // small screens keep top margin above p to 1rem
    > p {
      --flow-spacer: 1rem;
    }

    @include mq(small) {
      // greater than small screens, only increase top margin on p
      // if we're using an extra large font on the h1
      > .heading-1 + p {
        --flow-spacer: 2em;
      }
    }
  }
</style>
```

The schema is defined in the same folder.  
**`src/components/blocks/hero.template.ts`**
```ts
import type { Template } from 'tinacms';

export const heroBlockSchema: Template = {
  name: 'hero',
  label: 'Hero',
  fields: [
    {
      type: 'string',
      label: 'Title',
      name: 'title',
      ui: {
        component: 'textarea',
      },
    },
    {
      type: 'boolean',
      name: 'extraLargeTitle',
      label: 'Toggle extra large title font',
    },
    {
      type: 'string',
      label: 'Sub Title',
      name: 'subtitle',
      ui: {
        component: 'textarea',
      },
    },
    {
      type: 'boolean',
      name: 'withPadding',
      label: 'Use section padding on top and bottom',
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
      title: 'Title',
      extraLargeTitle: true,
      subtitle: 'Subtitle lorem ipsum',
      withPadding: true,
      width: 'regular',
    },
  },
};
```

And we can add this to the Page collection.  

**`tina/collections/page.ts`**
```diff
mport type { Collection } from 'tinacms';
import { ctaBlockSchema } from '../../src/components/blocks/cta.template';
import { dividerBlockSchema } from '../../src/components/blocks/divider.template';
+import { heroBlockSchema } from '../../src/components/blocks/hero.template';

export const PageCollection: Collection = {
  name: 'page',
...
      description:
        'The visible content of the page. When the page starts with a Hero block, its Headline is the main on-page heading — edit that to change what visitors see at the top.',
      ui: { visualSelector: true },
-     templates: [ctaBlockSchema, dividerBlockSchema],
+     templates: [ctaBlockSchema, dividerBlockSchema, heroBlockSchema],
    },
  ],
  defaultItem: () => {
...
```

## Adding to the Blocks component
The Hero Block needs to be added to the Blocks component in order for it to render when a page in the collection has it in the blocks list. And we needed to add passing in the new `withAccent` prop based on if the page had a gradient background at the top.  

**`src/components/blocks/Blocks.astro`**
```diff
---
import { tinaField } from '@tinacms/astro/tina-field';
import type { PageBlock } from '../../lib/tina/data';
import Cta from './Cta.astro';
import Divider from './Divider.astro';
+import Hero from './Hero.astro';

interface Props {
  data?: Array<PageBlock> | null;
+  withGradient?: boolean | false;
}

-const { data } = Astro.props;
+const { data, withGradient = false } = Astro.props;
---

{
...
          return <Cta data={block} />;
        case 'PageBlocksDivider':
          return <Divider data={block} />;
+       case 'PageBlocksHero':
+         return <Hero data={block} withAccent={withGradient} />;
      }
...
```

We need to get that `withGradient` prop from the parent to the Blocks component, which for us is always the PageBody Idland (at the moment).  
**`src/components/islands/PageBody.astro`**
```diff
...
---

{data?.withGradient && <Gradient />}
-{data && <Blocks data={blocks} />}
+{
+ data && (
+   <Blocks
+     data={blocks}
+     withGradient={data.withGradient ? data.withGradient : false}
+   />
+ )
+}
```

## Add to showcase and create a showcase with no gradient page to test the subtitle accent color
We have a showcase with gradient. Let's add our new Hero block to that to see it render and be editable in the visual editor.  

**`src/content/pages/showcase.mdx`**
```diff
---
seoTitle: Showcase
withGradient: true
blocks:
+ - title: |-
+     Travel
+     Food Fun
+   extraLargeTitle: true
+   subtitle: "Discover the perfect blend of adventure and flavor at Travel Fun Food! Dive into captivating travel stories and indulge your +taste buds with delectable culinary experiences. Join us on a journey of exploration and gastronomy, where every adventure is seasoned with +excitement. Ready to embark on a world of travel, fun, and food? \U0001F30D"
+   withPadding: true
+   width: regular
+   _template: hero
  - title: Want to get the latest insights on Travel Fun Food?
    subtitle: "We promise, we won't spam you"
...
```
We need to test if the font color changes to an accent color when a gradient is present. Might as well add another showcase page that has a gradient in the background into our CMS.  
**`src/content/pages/showcase-no-gradient.mdx`**
```mdx
---
seoTitle: Showcase (no gradient)
withGradient: false
blocks:
  - title: Send a message
    extraLargeTitle: false
    subtitle: Feel free to use the form below to drop us a message. We'll do our best to respond to your inquiry as soon as possible.
    withPadding: true
    width: regular
    _template: hero
  - withPadding: true
    _template: divider
  - title: Don't be so narrow-minded
    subtitle: Get it? Because this container is narrow... Nevermind
    withImage: false
    withPadding: true
    width: narrow
    _template: cta
---
```
I added a divider and CTA block here as well. Let's really party.
