## What does this commit do?
ArticleGrid is what we had named the oddly shaped grid of 4 articles that is on the Home page. This creates a template for min-CTA 
and makes it reusable by ArticleStrip and ArticleGrid. I made the articles be toggle filtered by "featured" and
updated the showcase page to match the home page. 

## Pull out the mini-CTA template from ArticleStrip
**`src/components/blocks/mini-cta.ts`**
```typescript
import type { TinaField } from 'tinacms';

export const miniCTA: TinaField = {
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
};
```

**`src/components/blocks/articlestrip.template.ts`**
```diff
import type { Template } from 'tinacms';
+import { miniCTA } from './mini-cta';

export const articleStripBlockSchema: Template = {
  name: 'articleStrip',
...
      name: 'featured',
      label: 'Filter to show featured articles',
    },
-   {
-     type: 'object',
-     label: 'Mini-CTA',
-     name: 'titleAction',
-     fields: [
-       {
-         type: 'string',
-         label: 'Title',
-         name: 'title',
-         ui: { component: 'textarea' },
-       },
-       { type: 'string', label: 'Label', name: 'label' },
-       { type: 'string', label: 'Link', name: 'link' },
-       {
-         type: 'boolean',
-         name: 'showTopBorder',
-         label: 'Show top border on Mini-CTA',
-       },
-     ],
-   },
+   miniCTA,
  ],
  ui: {
    defaultItem: {
...
```

## Create the ArticleGrid template and add to the PageCollection
**`src/components/blocks/articlegrid.template.ts`**
```typescript
import type { Template } from 'tinacms';
import { miniCTA } from './mini-cta';

export const articleGridBlockSchema: Template = {
  name: 'articleGrid',
  label: 'Article Grid',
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
    miniCTA,
  ],
  ui: {
    defaultItem: {
      title: 'Featured articles',
      featured: true,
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

**`tina/collections/page.ts`**
```diff
import type { Collection } from 'tinacms';
+import { articleGridBlockSchema } from '../../src/components/blocks/articlegrid.template';
import { articleStripBlockSchema } from '../../src/components/blocks/articlestrip.template';
import { contentBlockSchema } from '../../src/components/blocks/content.template';
import { ctaBlockSchema } from '../../src/components/blocks/cta.template';
@@ -41,6 +42,7 @@ export const PageCollection: Collection = {
        'The visible content of the page. When the page starts with a Hero block, its Headline is the main on-page heading — edit that to change what visitors see at the top.',
      ui: { visualSelector: true },
      templates: [
+       articleGridBlockSchema,
        articleStripBlockSchema,
        contentBlockSchema,
        ctaBlockSchema,
...
```

## Add to Blocks component and add the type into Tina data helper file

**`src/components/blocks/Blocks.astro`**
```diff
---
import { tinaField } from '@tinacms/astro/tina-field';
import type { PageBlock } from '../../lib/tina/data';
+import ArticleGrid from './ArticleGrid.astro';
import ArticleStrip from './ArticleStrip.astro';
import Content from './Content.astro';
import Cta from './Cta.astro';
...
  data?.map((block) => {
    const rendered = (() => {
      switch (block.__typename) {
+       case 'PageBlocksArticleGrid':
+         return <ArticleGrid data={block} />;
        case 'PageBlocksArticleStrip':
          return <ArticleStrip data={block} />;
        case 'PageBlocksContent':
...
```

**`src/lib/tina/data.ts`**
```diff
...
export type PageBlock = NonNullable<NonNullable<CmsPage['blocks']>[number]>;
export type PageBlockTypename = PageBlock['__typename'];

+export type ArticleGridBlock = Extract<
+ PageBlock,
+ { __typename: 'PageBlocksArticleGrid' }
+>;
export type ArticleStripBlock = Extract<
  PageBlock,
  { __typename: 'PageBlocksArticleStrip' }
...
```


## Create the ArticleGrid block component
**`src/components/blocks/ArticleGrid.astro`**
```astro
---
import type { ArticleGridBlock } from '../../lib/tina/data';
import { tinaField } from '@tinacms/astro/tina-field';
import ArticlePreview from '../ArticlePreview.astro';
import OverflowGrid from '../OverflowGrid.astro';
import ViewAllBlogs from '../ViewAllBlogs.astro';
import { listArticles, listFeaturedArticles } from '../../lib/tina/data';

interface Props {
  data: ArticleGridBlock;
}

const { data } = Astro.props;
let articles;
const numArticles = 4;
if (data.featured) {
  articles = await listFeaturedArticles(numArticles);
} else {
  articles = await listArticles(numArticles);
}
---

<section class="grid | section container flow">
  <h2 class="heading-2" data-tina-field={tinaField(data, 'title')}>
    {data.title}
  </h2>
  <div class="featured-grid">
    <ArticlePreview excerptLength="200" article={articles[0]} />
    <div class="featured-grid__sidebar">
      <OverflowGrid
        articles={articles.slice(1, articles.length)}
        excerptLength="0"
      />
    </div>
  </div>
  <ViewAllBlogs data={data.titleAction} />
</section>

<style lang="scss">
  @use '../../styles/abstracts' as *;

  .featured-grid {
    display: grid;
    gap: 1rem;

    @media (min-width: 800px) {
      --overflow-grid-direction: vertical;
      grid-template-columns: 1fr 1fr;

      .featured-grid__sidebar {
        --article-preview-layout: alternative;
      }
    }
  }

  .grid {
    --flow-spacer: #{$featured-content-block-padding};
  }
</style>
```

## Add to the showcase without gradient to test featured article toggle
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
  - title: Featured articles
    featured: true
    titleAction:
      title: No one knows where this possibly clicks through to.
      label: Dangling participle
      link: /articles
      showTopBorder: true
    _template: articleGrid
  - withPadding: true
    _template: divider
  - body: |
      # Keeping it narrow (Heading 1)

      This is some paragraph text. How about now?

      ## Not as ready to rumble (Heading 2)

      Huh.

      ### Maybe we should drink tea (Heading 3)

      Live change all of the time working!
    withPadding: true
    width: narrow
    _template: content
  - title: Don't be so narrow-minded
    subtitle: Get it? Because this container is narrow... Nevermind
    withImage: false
    withPadding: true
    width: narrow
    _template: cta
  - withPadding: true
    _template: divider
---
```

## Create a mirror of the Home page in the showcase template
**`src/content/pages/showcase.mdx`**
```mdx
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
  - title: Featured articles
    featured: true
    titleAction:
      title: We have got lot more exciting blogs for you. Feel free to explore them.
      label: View All Blogs
      link: /articles
      showTopBorder: true
    _template: articleGrid
  - title: Travel articles
    featured: false
    titleAction:
      title: We have got lot more exciting blogs for you. Feel free to explore them.
      label: View all blogs
      link: /articles
      showTopBorder: true
    _template: articleStrip
  - title: Want to get the latest insights on Travel Fun Food?
    subtitle: "We promise, we won't spam you"
    withImage: true
    withPadding: true
    width: regular
    _template: cta
---
```