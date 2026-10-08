## What does this commit do?

Entering the world of visual editing with TinaCMS and Astro, we're going to tackle making the Site Header and Site Footer editable. This task lets us see all the components necessary to hook into the TinaCMS visual editor and the result is that we can  
1. add, edit, and remove items from the primary navigation (About, Contact, Articles)
2. change the order of the items in the primary navigation
3. add, edit, and remove items from the social links menu (Icon Buttons leading to twitter, insta, etc)
4. change the order of the items from the social links menu

We also have to make a couple of changes to the styles to keep the sticky nav from breaking.

## New (to us) Tina components for visual editing  
In order for the Tina Admin panels to know that a page has items that can be clicked to edit in visual editing, we must add and register `TinaIslands`. And inside a TinaIsland, we need to connect TinaFields to the incoming data. For details on how data flows through the when using Tina with Astro, [read the docs on setting up Visual Editing with Astro](https://tina.io/docs/contextual-editing/astro).

## Create a collection for global config
First, we need to create a Tina Collection to define the fields that will populate our Admin panels and be the data model that flows to our UI when static assets are generated. 

**`tina/collections/global-config.ts`**
```typescript
import type { Collection } from 'tinacms';
import type { CmsConfigSocialLink } from '../../src/lib/tina/data';

export const GlobalConfigCollection: Collection = {
  name: 'config',
  label: 'Global Config',
  path: 'src/content/config',
  format: 'json',
  ui: {
    global: true,
  },
  fields: [
    {
      name: 'seo',
      label: 'Site Identity & SEO',
      description:
        'Site-wide identity. These values appear on every page — the Site Name is shown in the header navigation and used as the default browser title; the Description is the default for search results and social shares.',
      type: 'object',
      fields: [
        {
          name: 'title',
          label: 'Site Name',
          type: 'string',
          required: true,
          description:
            "Shown in the header navigation on every page. Lives in Global Config because it's the same site-wide — each page sets its own browser title via the Meta Title field on the page, and this Site Name is used as the fallback if a page is ever missing one.",
        },
        {
          name: 'description',
          label: 'Default Meta Description (SEO)',
          type: 'string',
          required: true,
          description:
            'Default description shown in search results and social-sharing previews when a page does not provide its own.',
        },
        {
          name: 'siteOwner',
          label: 'Site Owner (shown in footer)',
          required: true,
          type: 'string',
          description:
            'Your name or company name. Displayed in the site footer.',
          ui: {
            defaultValue: 'Your name here',
          },
        },
        {
          name: 'logo',
          label: 'Logo',
          type: 'image',
          description: 'Shown next to the Site Name in the header navigation.',
        },
      ],
    },
    {
      name: 'nav',
      label: 'Navigation Menu',
      description:
        'Links shown in the header navigation. Reorder, add, or remove items below. The Site Name shown to the left of these links is set in Site Identity & SEO above.',
      type: 'object',
      list: true,
      ui: {
        itemProps: (item) => {
          return {
            label: item.title,
          };
        },
      },
      fields: [
        {
          name: 'title',
          label: 'Link Label',
          description: 'The text shown in the nav for this link.',
          type: 'string',
          required: true,
        },
        {
          name: 'link',
          label: 'Link URL',
          description:
            'Where this nav item points (e.g. /about or https://example.com).',
          type: 'string',
          required: true,
        },
      ],
    },
    {
      name: 'socialLinks',
      label: 'Social Links',
      type: 'object',
      list: true,
      ui: {
        itemProps: (item: CmsConfigSocialLink) => {
          return {
            label: item.title ?? '',
          };
        },
      },
      fields: [
        {
          name: 'title',
          label: 'Title',
          type: 'string',
        },
        {
          name: 'link',
          label: 'Link',
          type: 'string',
        },
        {
          name: 'icon',
          label: 'Icon',
          description:
            'Any icon from the /public/images folder or subfolders eg: /images/instagram.svg',
          type: 'image',
        },
      ],
    },
  ],
};
```
And we can now add the collection to our tina config.  

**`tina/config.ts`**
```typescript
import { defineConfig } from 'tinacms';
import { ArticlesCollection } from './collections/articles';
import { GlobalConfigCollection } from './collections/global-config';
import { AuthorsCollection } from './collections/authors';

...

  schema: {
    collections: [
      ArticlesCollection,
      AuthorsCollection,
      GlobalConfigCollection,
    ],
  },
});
```
We need a place to store the global configuration for the users that will be editing things using the Tina Admin UI. We will treat it as content, same as we treated the authors. In the `src/content/` folder, add this file to mirror the existing content of the navigation menus in the SiteHeader and SiteFooter:   

**`src/content/config/config.json`**
```json
{
  "seo": {
    "title": "Travel Food Fun",
    "description": "Discover the perfect blend of adventure and flavor!",
    "siteOwner": "TinaCMS + Astro + Kevin Powell",
    "logo": "/images/logo.svg"
  },
  "nav": [
    {
      "title": "Home",
      "link": "/"
    },
    {
      "title": "Articles",
      "link": "/articles"
    },
    {
      "title": "About",
      "link": "/about"
    },
    {
      "title": "Contact",
      "link": "/contact"
    }
  ],
  "socialLinks": [
    {
      "title": "Instagram",
      "link": "https://instagram.com/tff",
      "icon": "/images/instagram.svg"
    },
    {
      "title": "Twitter",
      "link": "https://twitter.com/tff",
      "icon": "/images/twitter.svg"
    },
    {
      "title": "Facebook",
      "link": "https://facebook.com/tff",
      "icon": "/images/facebook.svg"
    }
  ]
}
```
You may have noticed in the collection field definitions that we need to define a new Type, `CmsConfigSocialLink`, in the tina data file. The most important changes are to create the query that Astro pages will use to get the global config and export the `CmsConfigSocialLink` and other types.

**`src/lib/tina/data.ts`**
```typescript
export const getConfig = () =>
  requestWithMetadata(client.queries.config({ relativePath: 'config.json' }));

...

export type CmsConfig = Awaited<ReturnType<typeof getConfig>>['data']['config'];

...

export type CmsConfigNav = NonNullable<NonNullable<CmsConfig['nav']>[number]>;
export type CmsConfigSocialLink = NonNullable<
  NonNullable<CmsConfig['socialLinks']>[number]
>;
export type CmsConfigSeo = NonNullable<CmsConfig['seo']>;

...

```

My tina data file already differed from where Kevin left off because I made some tweaks to filter in the GraphQL queries and take some query params, so I will include the entire file below:  

**`src/lib/tina/data.ts`**
```typescript
// @ts-nocheck (generated types/client appear after your first tinacms dev run)
import type { TinaRichTextContent } from '@tinacms/astro';
import { requestWithMetadata } from '@tinacms/astro/data';
import client from '../../../tina/__generated__/client';

export const getConfig = () =>
  requestWithMetadata(client.queries.config({ relativePath: 'config.json' }));

export const getArticle = (slug: string) =>
  requestWithMetadata(client.queries.article({ relativePath: `${slug}.md` }), {
    priority: 'primary',
  });

export const getAuthor = (slug: string) =>
  requestWithMetadata(client.queries.author({ relativePath: `${slug}.json` }), {
    priority: 'primary',
  });

// pageSize = 9999 is a hack to make all the articles come in descending order by date.
// Ignore pagination until later
export async function listArticles(pageSize: number = 9999) {
  const result = await client.queries.articleConnection({
    sort: 'date',
    last: pageSize,
  });
  return (result.data.articleConnection.edges ?? []).flatMap((edge) =>
    edge?.node ? [edge.node] : [],
  );
}

// default pageSize to 3 since we only use this on small Article Preview
// components
export async function listFeaturedArticles(pageSize: number = 3) {
  const result = await client.queries.articleConnection({
    filter: { featured: { eq: true } },
    sort: 'date',
    last: pageSize,
  });
  return (result.data.articleConnection.edges ?? []).flatMap((edge) =>
    edge?.node ? [edge.node] : [],
  );
}

export async function listAuthors() {
  const result = await client.queries.authorConnection({
    sort: 'name',
  });
  return (result.data.authorConnection.edges ?? []).flatMap((edge) =>
    edge?.node ? [edge.node] : [],
  );
}

export type CmsConfig = Awaited<ReturnType<typeof getConfig>>['data']['config'];
export type CmsArticle = Awaited<
  ReturnType<typeof getArticle>
>['data']['article'];
export type CmsAuthor = Awaited<ReturnType<typeof getAuthor>>['data']['author'];

export type CmsConfigNav = NonNullable<NonNullable<CmsConfig['nav']>[number]>;
export type CmsConfigSocialLink = NonNullable<
  NonNullable<CmsConfig['socialLinks']>[number]
>;
export type CmsConfigSeo = NonNullable<CmsConfig['seo']>;

/** Tina rich-text bodies are typed as `any` in the generated client; this is what `<TinaMarkdown>` expects. */
export type RichText = TinaRichTextContent;
```

Next, we need to register our TinaIslands that will be using CmsConfig objects from our new GlobalConfig Collection. I included the entire
`tina/islands.ts` file below since it was not something we went over at all in the BeyondCSS course (they didn't exit for Astro at the time).  

**`src/lib/tina/islands.ts`**
```typescript
// @ts-nocheck (generated types/client appear after your first tinacms dev run)
import type { IslandRegistry } from '@tinacms/astro/experimental';
import type { QueryResult } from '@tinacms/astro/data';

import type { ConfigQuery } from '../../tina/__generated__/types';
import type { CmsConfig } from './data';
import SiteHeader from '../../components/SiteHeader.astro';
import SiteFooter from '../../components/SiteFooter.astro';
import { getConfig } from './data';

export const islands: IslandRegistry = {
  global: {
    fetch: () => getConfig(),
    component: SiteHeader,
    wrapper: { tag: 'header', className: 'site-header' },
    propsFromData: (data) => ({
      config: (data as QueryResult<ConfigQuery>).data?.config as
        CmsConfig | undefined,
    }),
  },
  'global-footer': {
    fetch: () => getConfig(),
    component: SiteFooter,
    wrapper: { tag: 'div' },
    propsFromData: (data) => ({
      config: (data as QueryResult<ConfigQuery>).data?.config as
        CmsConfig | undefined,
    }),
  },
};
```

**`src/components/PrimaryNavigation.astro`**
```astro
---
const { label, id, class: className, ...rest } = Astro.props;
---

<nav {id} aria-label={label} class:list={[className]} {...rest}>
  <ul class="nav" {...rest}>
    <slot />
  </ul>
</nav>

<style lang="scss">
...
</style>
```
