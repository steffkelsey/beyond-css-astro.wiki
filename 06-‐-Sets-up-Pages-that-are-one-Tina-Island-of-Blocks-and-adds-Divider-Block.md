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

There is a reference to a divider template. It is a schema for a Block that we will create that will contain our existing Divider component (with some edits).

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

