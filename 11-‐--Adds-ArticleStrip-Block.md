## What does this commit do?
Creates an ArticleStrip Block that can eventually be used as a Block on the Home page and each instance of an Article page. The Article strip renders a horizontal strip of article previews and a mini-CTA. The articles will either be the three most recent of the three most recent featured articles

## Creating the template
**`src/components/blocks/articlestrip.template.ts`**
```typescript
import type { Template } from 'tinacms';

export const articleStripBlockSchema: Template = {
  name: 'articleStrip',
  label: 'Article Strip',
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
      name: 'featured',
      label: 'Filter to show featured articles',
    },
    {
      type: 'object',
      label: 'Mini-CTA',
      name: 'titleAction',
      fields: [
        {
          type: 'string',
          label: 'Title',
          name: 'title',
          ui: { component: 'textarea' },
        },
        { type: 'string', label: 'Label', name: 'label' },
        { type: 'string', label: 'Link', name: 'link' },
        {
          type: 'boolean',
          name: 'showTopBorder',
          label: 'Show top border on Mini-CTA',
        },
      ],
    },
  ],
  ui: {
    defaultItem: {
      title: 'Title',
      featured: false,
      titleAction: {
        title:
          'We have got lot more exciting blogs for you. Feel free to explore them.',
        label: 'View All Blogs',
        link: '/articles',
        showTopBorder: true,
      },
    },
  },
};
```
We can add that template to our PageCollection.  
**`tina/collections/page.ts`**
```diff
import type { Collection } from 'tinacms';
+import { articleStripBlockSchema } from '../../src/components/blocks/articlestrip.template';
import { contentBlockSchema } from '../../src/components/blocks/content.template';
import { ctaBlockSchema } from '../../src/components/blocks/cta.template';
import { dividerBlockSchema } from '../../src/components/blocks/divider.template';
@@ -40,6 +41,7 @@ export const PageCollection: Collection = {
        'The visible content of the page. When the page starts with a Hero block, its Headline is the main on-page heading — edit that to change what visitors see at the top.',
      ui: { visualSelector: true },
      templates: [
+       articleStripBlockSchema,
        contentBlockSchema,
        ctaBlockSchema,
        dividerBlockSchema,
...
```


## Add to the showcase to test
And finally we can add two instances of ArticleStrip into our showcase - one that shows the most recent featured articles and one for the most recent of all articles.  
**`src/content/pages/showcase.mdx`**
```diff
---
seoTitle: Showcase
withGradient: true
blocks:
  - title: |-
      Travel
      Food Fun
    extraLargeTitle: true
    subtitle: "Discover the perfect blend of adventure and flavor at Travel Fun Food! Dive into captivating travel stories and indulge your taste buds with delectable culinary experiences. Join us on a journey of exploration and gastronomy, where every adventure is seasoned with excitement. Ready to embark on a world of travel, fun, and food? \U0001F30D"
    withPadding: true
    width: regular
    _template: hero
  - title: Want to get the latest insights on Travel Fun Food?
    subtitle: "We promise, we won't spam you"
    withImage: true
    withPadding: true
    width: regular
    _template: cta
  - withPadding: true
    _template: divider
+ - title: Travel articles
+   featured: false
+   titleAction:
+     title: We have got lot more exciting blogs for you. Feel free to explore them.
+     label: View All Blogs
+     link: /articles
+     showTopBorder: true
+   _template: articleStrip
+ - title: Featured articles
+   featured: true
+   titleAction:
+     title: We have got lot more exciting blogs for you. Feel free to explore them.
+     label: View All Blogs
+     link: /articles
+     showTopBorder: true
+   _template: articleStrip
  - title: Food fun and whatever?
    subtitle: I gave away all your hats
    withImage: false
...
```