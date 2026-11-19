On the About and Contact pages, we have blocks of text that could come from CMS managed markdown like the articles in Articles Collection do. We need a block that can be added/removed to out Blocks list that can render markdown content. 

## What does this commit do?
Adds a Content block for storing rich text in the CMS on any page in the Page Collection. Then adds example content blocks to the showcase and showcase-no-gradient example pages. 

## Create the Content Block

First, let's add the new type to tina data.ts.  
**`tina/collections/page.ts`**
```diff
...
export type PageBlock = NonNullable<NonNullable<CmsPage['blocks']>[number]>;
export type PageBlockTypename = PageBlock['__typename'];

+export type ContentBlock = Extract<
+  PageBlock,
+  { __typename: 'PageBlocksContent' }
+>;
export type CtaBlock = Extract<PageBlock, { __typename: 'PageBlocksCta' }>;
export type DividerBlock = Extract<
  PageBlock,
...
```

And create the Content block component.  
**`src/components/blocks/Content.astro`**
```astro
---
import TinaMarkdown from '@tinacms/astro/TinaMarkdown.astro';
import { tinaField } from '@tinacms/astro/tina-field';
import type { ContentBlock } from '../../lib/tina/data';

interface Props {
  data: ContentBlock;
  class?: string | null;
}

const { data, class: className } = Astro.props;
const type = data.width;
const hasType = type !== 'regular';
---

<section
  class:list={['container', data.withPadding && 'section', className]}
  data-type={hasType && type}
  data-tina-field={tinaField(data, 'body')}
>
  <TinaMarkdown content={data.body} />
</section>
```

You can see how similar it is to the code from the ArticleBody component - using TinaMarkdown to render the data. Next, we need the schema.  

**`src/components/blocks/content.template.ts`**
```ts
import type { Template } from 'tinacms';

export const contentBlockSchema: Template = {
  name: 'content',
  label: 'Content',
  fields: [
    { type: 'rich-text', label: 'Body', name: 'body' },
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
      body: {
        type: 'root',
        children: [
          {
            type: 'p',
            children: [
              {
                type: 'text',
                text: 'Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Donec odio.',
              },
            ],
          },
        ],
      },
      withPadding: true,
      width: 'regular',
    },
  },
};
```

And last add it to the blocks list in the Page Collection.  

**`tina/collections/page.ts`**
```diff
import type { Collection } from 'tinacms';
+import { contentBlockSchema } from '../../src/components/blocks/content.template';
import { ctaBlockSchema } from '../../src/components/blocks/cta.template';
import { dividerBlockSchema } from '../../src/components/blocks/divider.template';
import { heroBlockSchema } from '../../src/components/blocks/hero.template';
...
      description:
        'The visible content of the page. When the page starts with a Hero block, its Headline is the main on-page heading — edit that to change what visitors see at the top.',
      ui: { visualSelector: true },
-     templates: [ctaBlockSchema, dividerBlockSchema, heroBlockSchema],
+     templates: [
+       contentBlockSchema,
+       ctaBlockSchema,
+       dividerBlockSchema,
+       heroBlockSchema,
+     ],
    },
  ],
  defaultItem: () => {
...
```
## Add to a showcase page for rendering and editing

**`src/content/pages/showcase-no-gradient.mdx`**
```diff
...
    _template: cta
+  - body: |
+     # Keeping it narrow (Heading 1)
+
+     This is some paragraph text. How about now?
+
+     ## Not as ready to rumble (Heading 2)
+
+     Huh.
+
+     ### Maybe we should drink tea (Heading 3)
+
+     Live change all of the time working!
+   withPadding: true
+   width: narrow
+   _template: content
---
```
