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
