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

## Create a type and add to Blocks.astro

Next we will create the ArticleStrip type in the Tina data file.
**`src/lib/tina/data.ts`**
```diff
...
export type PageBlock = NonNullable<NonNullable<CmsPage['blocks']>[number]>;
export type PageBlockTypename = PageBlock['__typename'];

+export type ArticleStripBlock = Extract<
+  PageBlock,
+  { __typename: 'PageBlocksArticleStrip' }
+>;
export type ContentBlock = Extract<
  PageBlock,
  { __typename: 'PageBlocksContent' }
...
```

And then we can add parsing and rendering into the Blocks component
**`src/components/blocks/Blocks.astro`**
```diff
---
import { tinaField } from '@tinacms/astro/tina-field';
import type { PageBlock } from '../../lib/tina/data';
+import ArticleStrip from './ArticleStrip.astro';
import Content from './Content.astro';
import Cta from './Cta.astro';
import Divider from './Divider.astro';
@@ -18,6 +19,8 @@ const { data, withGradient = false } = Astro.props;
  data?.map((block) => {
    const rendered = (() => {
      switch (block.__typename) {
+       case 'PageBlocksArticleStrip':
+         return <ArticleStrip data={block} />;
        case 'PageBlocksContent':
          return <Content data={block} class="flow full-article" />;
        case 'PageBlocksCta':
```

## Create the ArticleStrip block component
For the above Blocks component to render an ArticleStrip block component, we need to create one. Below is a version that contains the `ViewAllBlogs` component which will have to alter to accept this new data structure from the CMS.  
**`src/components/blocks/ArticleStrip.astro`**
```astro
---
import type { ArticleStripBlock } from '../../lib/tina/data';
import { tinaField } from '@tinacms/astro/tina-field';
import OverflowGrid from '../OverflowGrid.astro';
import ViewAllBlogs from '../ViewAllBlogs.astro';
import { listArticles, listFeaturedArticles } from '../../lib/tina/data';

interface Props {
  data: ArticleStripBlock;
}
const { data } = Astro.props;
let articles;
const numArticles = 3;
if (data.featured) {
  articles = await listFeaturedArticles(numArticles);
} else {
  articles = await listArticles(numArticles);
}
---

<section class="strip | flow container section">
  <h2 class="heading-2" data-tina-field={tinaField(data, 'title')}>
    {data.title}
  </h2>
  <div class="grid-auto-fit">
    <OverflowGrid {articles} columnSize="60%" />
  </div>
  <ViewAllBlogs data={data.titleAction} />
</section>

<style lang="scss">
  @use '../../styles/abstracts' as *;

  .strip {
    --flow-spacer: #{$featured-content-block-padding};
  }
</style>
```

## Updating the ViewAllBlogs component
The ViewAllBlogs component needed some changes to accept the new data type from the CMS and still be backwards compatible with the 
legacy pages. I added the `Action` interface which includes an unfamiliar properties: `_content_source`. This is metadata used by Tina to 
connect rendered component to data from the Tina query that pulled this content from the CMS. 
**`src/components/ViewAllBlogs.astro`**
```diff
---
import { tinaField } from '@tinacms/astro/tina-field';
import Button from './Button.astro';
-const { class: className = '', withBorder } = Astro.props;

+interface Action {
+ title?: string | null;
+ label?: string | null;
+ showTopBorder: boolean | null;
+ _content_source?: {
+   queryId: string;
+   path: (string | number)[];
+   expandedPath: (string | number)[];
+ };
+}
+interface Props {
+ data?: Action | null;
+ withBorder?: boolean | false;
+ class?: string | null;
+}

+const { class: className = '', data, withBorder } = Astro.props;
+const showBorder = withBorder || data?.showTopBorder;
---

-<div class:list={[withBorder && 'border-top padding-block-start-8', className]}>
- <p>We have got lot more exciting blogs for you. Feel free to explore them.</p>
- <Button theme="secondary" href="/articles">View all blogs</Button>
+<div class:list={[showBorder && 'border-top padding-block-start-8', className]}>
+ <p data-tina-field={tinaField(data, 'title')}>
+   {
+     (data?.title && data?.title) ||
+       'We have got lots more exciting blogs for you. Feel free to explore them.'
+    }
+ </p>
+ <Button
+   theme="secondary"
+   href="/articles"
+   data-tina-field={tinaField(data, 'label')}
+ >
+   {(data?.label && data?.label) || 'View all blogs'}
+ </Button>
</div>

<style lang="scss">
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