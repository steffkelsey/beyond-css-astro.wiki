Before we try to tackle editing pages from the Pages collection, let's look at the other smaller collection and deal with it first. Understanding how each individual Article can be edited with the Visual Editor is a good in-between step from the Global Config before we tackle the Pages.

## What does this commit do?
This commit will allow admin users to edit each Article with the visual editor which is easier to find and more intuitive to use than digging through the Tina menus to find and edit the articles using "Edit in Admin" panels. Also, the About the Author will be editable on each Article in the visual editor as well (with changes saved to the Author in the Authors Collection).

This requires a pretty big refactor of the `src/pages/articles/[...slug].astro` because we need to add and register a TinaIsland for communicating the real-time edits in the visual editor to the rendered components.

## Adding TinaFields to the AboutTheAuther component
Starting from the smallest component and working up to the biggest, we need to add TinaFields to the AboutTheAuthor component. In order for the TinaField to work, we need to refactor the props to be a CmsAuthor instead of name, image, and description individually. It is necessary for binding the TinaField using the tinaField helper function to extract the required metadata object from our data structure. When passed in individually, the metadata is lost (we will come back to this later when we are in a spot where it was a bummer to refactor to pass an entire object).

**`src/components/AboutTheAuthor.astro`**
```astro
---
import { tinaField } from '@tinacms/astro/tina-field';
import type { CmsAuthor } from '../lib/tina/data';

interface Props {
  author?: CmsAuthor | null;
}
const { author } = Astro.props;
---

<aside class="flow">
  <h2 class="fs-500 fw-semi-bold">About the author</h2>
  <div class="author">
    <img
      class="border-radius-2"
      src=`${author?.image}`
      alt=""
      data-tina-field={tinaField(author, 'image')}
    />
    <div>
      <h3
        class="fs-600 fw-semi-bold"
        data-tina-field={tinaField(author, 'name')}
      >
        {author?.name}
      </h3>
      <p
        class="clr-neutral-300"
        data-tina-field={tinaField(author, 'description')}
      >
        {author?.description}
      </p>
    </div>
  </div>
</aside>
...
```

Now that we made that change, we like to think that the About the Author section of each Article would be editable from the Visual Editor, but we are disappointed! All we did is create instructions for how data is injected into the view on each update from the editor, but without a TinaIsland, no updates will be sent.


## Back to TinaIsland
Recalling the major surgery we had to do before we could hook up the SiteHeader and SiteFooter components into visual editing, we will need to do the same here. This one is a little trickier because we are not just adding TinaIslands to the BaseLayout to wrap around existing components, we need to create a component that will be the wrapper for the ArticleBody and register that with Tina as an island and then create a new layout to slot in the island. It will be made clear in the code. And we will need 

Knowing that we will need a new TinaIsland means that we will have to address the layout. No better place than the page in src/pages for the slug for each article.  

**`src/pages/articles/[...slug].astro`**
```astro
---
import ArticlePost from '../../layouts/ArticlePost.astro';
import TinaIsland from '@tinacms/astro/TinaIsland.astro';
import ArticleBody from '../../components/islands/ArticleBody.astro';
import { getArticle, listArticles } from '../../lib/tina/data';
import { islands } from '../../lib/tina/islands';

export async function getStaticPaths() {
  const articles = await listArticles();

  return articles.map((node) => ({
    params: { slug: node._sys.filename },
  }));
}

const slug = (Astro.params.slug ?? '').toString();
const a1 = await getArticle(slug);
const article = a1.data?.article;
if (!article) return new Response('Not Found', { status: 404 });

const layoutProps = {
  title: article.title ?? '',
  description: article.subtitle ?? '',
  author: article.author?.name ?? '',
  slug: slug,
};
---

<ArticlePost {...layoutProps}>
  <TinaIsland
    name="article"
    wrapper={islands.article.wrapper}
    params={{ slug }}
    primary
  >
    <ArticleBody data={article} />
  </TinaIsland>
</ArticlePost>
```

We are no longer using BaseLayout directly here, but a new layout called ArticlePost. Let's check that out:  

**`src/layouts/ArticlePost.astro`**
```astro
---
import BaseLayout from './BaseLayout.astro';
import { listFeaturedArticles } from '../lib/tina/data';
import OverflowGrid from '../components/OverflowGrid.astro';
import CallToAction from '../components/CallToAction.astro';
import Divider from '../components/Divider.astro';
import ViewAllBlogs from '../components/ViewAllBlogs.astro';

interface Props {
  title: string;
  description: string;
  author?: string | null;
  slug: string;
}

const featuredArticles = await listFeaturedArticles(3);

const { title, description, author, slug } = Astro.props;
---

<BaseLayout
  title={title}
  description={description}
  author={author}
  ogimage={`/open-graph/${slug}.png`}
>
  <slot />
  <!-- TODO create blocks out of below for visual editing -->
  <section class="section container">
    <Divider />
  </section>

  <section class="featured section flow container">
    <h2 class="heading-2">Featured travel articles</h2>
    <div class="grid-auto-fit">
      <OverflowGrid articles={featuredArticles.slice(0, 3)} columnSize="60%" />
    </div>
    <ViewAllBlogs withBorder />
  </section>

  <section class="section container">
    <CallToAction withImage />
  </section>
  <!-- End TODO -->
</BaseLayout>

<style lang="scss">
  @use '../styles/abstracts' as *;

  .featured {
    --flow-spacer: #{$featured-content-block-padding};
  }
</style>
```
A good chunk of the code from the previous version of the layout ended up here, with a slot for where the Article will go and the other components that we eventually want to add to Tina visual editing parked with a TODO comment to deal with later. Let's look at the ArticleBody that will be slotted in:  

**`src/components/islands/ArticleBody.astro`**
```astro
---
import AboutTheAuthor from '../../components/AboutTheAuthor.astro';
import FormattedDate from '../../components/FormattedDate.astro';
import Tag from '../../components/Tag.astro';
import FullBleedImage from '../../components/FullBleedImage.astro';
import TinaMarkdown from '@tinacms/astro/TinaMarkdown.astro';
import { tinaField } from '@tinacms/astro/tina-field';
import type { CmsArticle } from '../../lib/tina/data';

interface Props {
  data: CmsArticle;
}

const { data } = Astro.props;
---

<div class="section container flow" data-type="narrow">
  <div class="meta">
    <div class="flex-group align-center">
      {data.tags.map((tag) => <Tag class="tag" {tag} />)}
      <span data-tina-field={tinaField(data, 'date')}
        ><FormattedDate date={data.date} /></span
      >
    </div>
    <a
      href="#"
      class="flex-group align-center"
      style="--flex-column-gap: .5rem; flex-wrap: nowrap; align-self: baseline;"
    >
      <img src="/images/share.svg" alt="" />
      <span>Share</span>
    </a>
  </div>
  <h1 class="heading-2" data-tina-field={tinaField(data, 'title')}>
    {data.title}
  </h1>
  <h3
    class="clr-neutral-300 fs-600"
    data-tina-field={tinaField(data, 'subtitle')}
  >
    {data.subtitle}
  </h3>
  <div data-tina-field={tinaField(data, 'imageSrc')}>
    <FullBleedImage src={data.imageSrc} alt={data.imageAlt} />
  </div>
  <div data-tina-field={tinaField(data, 'body')} class="full-article flow">
    <TinaMarkdown content={data.body} />
  </div>
  <AboutTheAuthor author={data.author} />
</div>

<style lang="scss">
  @use '../../styles/abstracts' as *;

  .meta {
    width: 100%;
    display: flex;
    gap: 1rem;
    justify-content: space-between;
  }
</style>
```
The big changes in the ArticleBody compared to how we were rendering the article before is the TinaFields which are required for the realtime updating to work in the visual editor. Of course, the last piece to connect is to register our TinaIsland with our new wrapper.

**`src/lib/tina/islands.ts`**
```ts
// @ts-nocheck (generated types/client appear after your first tinacms dev run)
import type { IslandRegistry } from '@tinacms/astro/experimental';
import type { QueryResult } from '@tinacms/astro/data';

import type { ArticleQuery, ConfigQuery } from '../../tina/__generated__/types';
import type { CmsArticle, CmsConfig } from './data';
import ArticleBody from '../../components/islands/ArticleBody.astro';
import SiteHeader from '../../components/SiteHeader.astro';
import SiteFooter from '../../components/SiteFooter.astro';
import { getArticle, getConfig } from './data';

export const islands: IslandRegistry = {
  article: {
    fetch: (_request, params) => getArticle(params.get('slug') ?? ''),
    component: ArticleBody,
    wrapper: { tag: 'article' },
    propsFromData: (data) => ({
      data: (data as QueryResult<ArticleQuery>).data?.article as
        CmsArticle | undefined,
    }),
  },
  global: {
    fetch: () => getConfig(),
    component: SiteHeader,
...
...
```
The `fetch` for the article island takes params (where the global config did not). We need to be editing and updating the article that matches the slug from the request. The result of the fetch has the article parsed out and placed as a prop with the CmsArticle type onto the ArticleBody. This completes the circuit!

