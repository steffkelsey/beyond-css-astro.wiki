The biggest chunk in the larger goal of making every page editable with the visual editor is to work on the pages that are currently not editable in TinaCMS at all. 

## What does this commit do?
The changes contain the basic setup for adding Blocks and Pages that boil down to configurable ordered lists of Blocks.

- removes <main> from the BaseLayout because the island-wrapper is using main (prevents double main)
- adds a Blocks component which is basically a registry for all future Blocks in the project
- adds an Island named PageBlock whose only job is to render Blocks
- adds a Divider Block with template. Only prop in the template is 'withPadding' to add/remove section padding
- alters the Divider component (not to be confused with the new Block) by adding a thickness prop
- create a Page Collection for storing and editing content for pages in TinaCMS
- creates temporary 'showcase' page for working on all the blocks. Source in src/content/pages/showcase

## Creating a new Tina Collection
There are quite a few moving parts here. When that happens I look for an entry into the problem either from the part that would be considered the parent of everything else and move down or from the component that is the smallest child and move up. It's a chicken or an egg - either way you are going to be defining something that references something that is yet to be defined - just pick one. For this problem, I decided to start at the parts that are most like the parents that will contain everything else. We need to create space in the CMS for holding content that does not yet exist in the CMS. We know from previous TinaCMS commits that we need a Collection. 

The Page Collection will have all the editable pages in our site and is where we will slowly port all of our current pages into. A Page is a defined as a list of blocks, or page sections, of which we currently have zero. And we also don't have any pages yet in the `src/content/pages` folder. This Page Collection is the chicken. The eggs will follow.

We need to include our new collection in the tina config.  

**`tina/config.ts`**
```diff
import { ArticlesCollection } from './collections/articles';
import { GlobalConfigCollection } from './collections/global-config';
import { AuthorsCollection } from './collections/authors';
+import { PageCollection } from './collections/page';
...
...
  schema: {
    collections: [
      ArticlesCollection,
      AuthorsCollection,
      GlobalConfigCollection,
+     PageCollection,
    ],
  },
});
```

**`tina/collections/page.ts`**
```ts
import type { Collection } from 'tinacms';
import { dividerBlockSchema } from '../../src/components/blocks/divider.template';

export const PageCollection: Collection = {
  name: 'page',
  label: 'Pages',
  path: 'src/content/pages',
  format: 'mdx',
  ui: {
    router({ document }) {
      return `/${document._sys.filename}`;
    },
  },
  fields: [
    {
      name: 'seoTitle',
      label: 'Meta Title (SEO)',
      type: 'string',
      isTitle: true,
      required: true,
      description:
        "Shown in the browser tab and search results — not on the page itself. To change the heading visitors see at the top of the page, edit the Headline of the page's Hero block (if it has one) in Page Sections below.",
    },
    {
      type: 'object',
      list: true,
      name: 'blocks',
      label: 'Page Sections',
      description:
        'The visible content of the page. When the page starts with a Hero block, its Headline is the main on-page heading — edit that to change what visitors see at the top.',
      ui: { visualSelector: true },
      templates: [dividerBlockSchema],
    },
  ],
};
```

The first field is a title for html meta (we also want displayed in the browser chrome) and the second field is the list of Block objects. In that list, there is a reference to a dividerBlockSchema of type divider template. It is a schema for a Block that we will create that will contain our existing Divider component (with some edits). The code for the schema is added next.  

**`src/components/blocks/divider.template.ts`**
```ts
import type { Template } from 'tinacms';

export const dividerBlockSchema: Template = {
  name: 'divider',
  label: 'Divider',
  fields: [
    {
      type: 'boolean',
      name: 'withPadding',
      label: 'Use section padding on top and bottom',
    },
  ],
  ui: {
    defaultItem: {
      withPadding: true,
    },
  },
};
```

Recalling to when we setup Collections in past commits, we need to add some helper methods to the `data.ts` file in the `lib/tina` folder to make life easier.  

**`src/lib/tina/data.ts`**  
```ts
...

export const getPage = (slug: string) =>
  requestWithMetadata(client.queries.page({ relativePath: `${slug}.mdx` }), {
    priority: 'primary',
  });

...
...

export async function listPages() {
  const result = await client.queries.pageConnection();
  return (result.data.pageConnection.edges ?? []).flatMap((edge) =>
    edge?.node ? [edge.node] : [],
  );
}

...
...
export type CmsPage = Awaited<ReturnType<typeof getPage>>['data']['page'];

export type PageBlock = NonNullable<NonNullable<CmsPage['blocks']>[number]>;
export type PageBlockTypename = PageBlock['__typename'];

export type DividerBlock = Extract<
  PageBlock,
  { __typename: 'PageBlocksDivider' }
>;
...
```

The first two new functions, `getPage()` and `listPages()` are pretty self explanatory. They handle the collection queries for a single item and multiple items respectively. The `CmsPage` type is a new type that has the fields from the Page collection we recently defined. The PageBlock type comes from the `blocks` field in the Page Collection. And the `PageBlockTypename` is pulling from the names of each item in the `blocks` list. And last the `DividerBlock` will have the fields defined in the `divider.template.ts` schema and is pulled out of the `PageBlock` by `__typename`. Get used to extracting types pulled from the PageBlock list that where the schema is defined and saved in the `src/components/blocks` folder because we are going to repeat this process over and over in the remaining commits to build out what is needed to present and edit data on each page.

## Creating the new layout and island

Now that we defined our collection, we need a layout and a TinaIsland to display and edit the new type of managed content. First, we will create a new layout. The layout is going to work for every page that we are going to add in the `src/content/pages` folder going forward.  

**`src/pages/[...slug].astro`**
```astro
---
import BaseLayout from '../layouts/BaseLayout.astro';
import TinaIsland from '@tinacms/astro/TinaIsland.astro';
import PageBody from '../components/islands/PageBody.astro';
import { getConfig, getPage, listPages } from '../lib/tina/data';
import { islands } from '../lib/tina/islands';

export async function getStaticPaths() {
  const pages = await listPages();
  return pages
    .map((node) => node._sys.filename)
    .filter((slug) => slug !== 'home')
    .map((slug) => ({ params: { slug } }));
}

const slug = (Astro.params.slug ?? '').toString();
const page = await getPage(slug);
const data = page.data?.page;
if (!data) return new Response('Not Found', { status: 404 });
const config = (await getConfig()).data?.config ?? null;
---

<BaseLayout title={data.seoTitle || config?.seo?.title || 'Untitled'}>
  <TinaIsland
    name="page"
    wrapper={islands.page.wrapper}
    params={{ slug }}
    primary
  >
    <PageBody data={data} />
  </TinaIsland>
</BaseLayout>
```

The layout is similar to the one we just made for each rendering each article. We use `getStaticPaths` to load all the pages from the `src/content/pages` folder using our new helper function, `listPages`, and return the batch to be generated as HTML pages. The rest of the frontmatter is for getting the CmsPage to be injected as a prop into each page.  We have a new TinaIsland declared in the HTML and a new component, `PageBody`, that we must define. We will start with the PageBody below.  

**`src/components/islands/PageBody.astro`**
```astro
---
import Blocks from '../blocks/Blocks.astro';
import type { CmsPage } from '../../lib/tina/data';

interface Props {
  data?: CmsPage | null;
}

const { data } = Astro.props;
const blocks = (data?.blocks ?? []).filter((b) => b !== null);
---

{data && <Blocks data={blocks} />}
```

Before we register the wrapper with the other TinaIslands, let's first create the Blocks component which handles displaying the list of blocks that will make up each page managed by the CMS. Remember when we defined the Page Collection, the only field that generates visible components is the list of blocks. 

**`src/components/blocks/Blocks.astro`**
```astro
---
import { tinaField } from '@tinacms/astro/tina-field';
import Divider from './Divider.astro';
import type { PageBlock } from '../../lib/tina/data';

interface Props {
  data?: Array<PageBlock> | null;
}

const { data } = Astro.props;
---

{
  data?.map((block) => {
    const rendered = (() => {
      switch (block.__typename) {
        case 'PageBlocksDivider':
          return <Divider data={block} />;
      }
    })();
    return (
      <>
        <div data-tina-field={tinaField(block)}>{rendered}</div>
      </>
    );
  })
}
```
This component uses a little more TypeScript and Astro magic to work. We are using a map to render each block inside a TinaField. At the moment, the only possible block type that can be rendered is a Divider. To make a Divider Block, it is simply a small wrapper around the Divider component.

**`src/components/blocks/Divider.astro`**
```astro
---
import Divider from '../Divider.astro';
import type { DividerBlock } from '../../lib/tina/data';

interface Props {
  data: DividerBlock;
}
const { data } = Astro.props;
---

<div class:list={['container', data.withPadding && 'section']}>
  <Divider />
</div>
```

Back to the TinaIsland to deal with the wrapper.  

**`src/lib/tina/islands.ts`**
```ts
// @ts-nocheck (generated types/client appear after your first tinacms dev run)
import type { IslandRegistry } from '@tinacms/astro/experimental';
import type { QueryResult } from '@tinacms/astro/data';

import type {
  ArticleQuery,
  ConfigQuery,
  PageQuery,
} from '../../tina/__generated__/types';
import type { CmsArticle, CmsConfig, CmsPage } from './data';
import PageBody from '../../components/islands/PageBody.astro';
...
import { getArticle, getConfig, getPage } from './data';

export const islands: IslandRegistry = {
  page: {
    fetch: (_request, params) => getPage(params.get('slug') ?? 'home'),
    component: PageBody,
    wrapper: { tag: 'main' },
    propsFromData: (data) => ({
      data: (data as QueryResult<PageQuery>).data?.page as CmsPage | undefined,
    }),
  },
...
```
Remember the point of this registry is for the visual editor to work in the Tina Admin, so we are telling the admin how to get the data for this TinaIsland when appears and how to set the data as a prop with the CmsPage type. The one small bit that ends up causing us some toil is that I used the `main` tag as the wrapper tag. In order to stay backward compatible with all the other layouts and still use the BaseLayout, we have to make some tweaks to every other legacy page. The changes are below, starting with BaseLayout.  

**`src/layouts/BaseLayout.astro`**
```diff
...
    <TinaIsland name="global" wrapper={islands.global.wrapper}>
      <SiteHeader config={config} />
    </TinaIsland>
-    <main id="main">
+      <slot />
-    </main>
 

    <TinaIsland name="global-footer" wrapper={islands['global-footer'].wrapper}>
      <SiteFooter config={config} />
    </TinaIsland>
...
```

Last, we need a new page in the `src/content/pages` folder to see everything come together from the CMS into a page rendered of a list of Blocks. The only Block we have is the divider, so we're going to add a temporary page, `showcase`, below.  

**`src/content/pages/showcase.mdx`**
```mdx
---
seoTitle: Showcase
blocks:
  - withPadding: true
    _template: divider
---
```

From local dev, we can navigate to http://localhost:4321/showcase and see our new tinaCMS managed page, one divider! With padding. The padding on this divider adding/removing divider blocks can all be done from the visual editor here, http://localhost:4321/admin/index.html#/~/showcase, with live reload.

Last, we need to fix our legacy pages since we pulled out the main div to be in our tinaIsland wrapper.  

**`src/pages/404.astro`**
```diff
...
---
<BaseLayout>
+ <main id="main">
    <div class="container">
      <h1 class="heading-2 margin-block-12">
        <span class="fs-900">Oh no!</span><br />The page you're looking for
        doesn't exist!
      </h1>
    </div>
+ </main>
</BaseLayout>
```

**`src/pages/about.astro`**
```diff
...
---

<BaseLayout title="About">
+ <main id="main">
    <section class="hero | section container flow" data-type="narrow">
...
+ </main>
</BaseLayout>
...
```

**`src/pages/articles/index.astro`**
```diff
...
---

<BaseLayout title="Food Fun Travel | Articles" withGradient>
+ <main id="main">
    <div class="container">
    
    ...
    
+ </main>
</BaseLayout>
...
```

**`src/pages/contact.astro`**
```diff
...
---

<BaseLayout title="Contact">
+ <main id="main">
    <section class="hero | section flow container" data-type="narrow">
    ...
+ </main>
</BaseLayout>
...
```

**`src/pages/index.astro`**
```diff
...
---

<BaseLayout withGradient title="Travel Food Fun">
+ <main id="main">
    <div class="container">
    ...
    </div>
+ </main>
</BaseLayout>
...
```

**`src/pages/tags/[...slug].astro`**
```diff
...
---

<BaseLayout>
+ <main id="main">
    <div class="container flow">
    ...
    </div>
+ </main>
</BaseLayout>
...
```

