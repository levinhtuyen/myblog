<script setup lang="ts">
interface ContentEntry {
  _path: string
  title?: string
  description?: string
  image?: string
  date?: string
  author?: string
}

interface ArticleCard {
  _path: string
  title: string
  description: string
  image: string
  date: string
  author: string
  type: 'post' | 'feel'
  typeLabel: string
  badgeClass: string
}

function parseEntryDate(value?: string) {
  if (!value) {
    return 0
  }

  const [day, month, year] = value.split('/')

  if (day && month && year) {
    return new Date(Number(year), Number(month) - 1, Number(day)).getTime()
  }

  return new Date(value).getTime() || 0
}

function normalizeEntries(
  entries: ContentEntry[],
  type: 'post' | 'feel',
): ArticleCard[] {
  const typeLabel = type === 'post' ? 'Post' : 'Feel'
  const badgeClass =
    type === 'post'
      ? 'bg-sky-100 text-sky-700 dark:bg-sky-500/20 dark:text-sky-200'
      : 'bg-rose-100 text-rose-700 dark:bg-rose-500/20 dark:text-rose-200'

  return entries
    .filter((entry) => entry._path && entry.title)
    .sort(
      (left, right) => parseEntryDate(right.date) - parseEntryDate(left.date),
    )
    .slice(0, 3)
    .map((entry) => ({
      _path: entry._path,
      title: entry.title || '',
      description: entry.description || '',
      image: entry.image || '/images/project-1.png',
      date: entry.date || '',
      author: entry.author || 'TuyenLe',
      type,
      typeLabel,
      badgeClass,
    }))
}

const { data: articles } = await useAsyncData(
  'home-latest-articles',
  async () => {
    const [posts, feels] = await Promise.all([
      queryContent('/post').find() as Promise<ContentEntry[]>,
      queryContent('/feel').find() as Promise<ContentEntry[]>,
    ])

    return [
      ...normalizeEntries(posts, 'post'),
      ...normalizeEntries(feels, 'feel'),
    ].sort(
      (left, right) => parseEntryDate(right.date) - parseEntryDate(left.date),
    )
  },
)
</script>

<template>
  <section class="body-font py-14 text-gray-600 md:py-20">
    <h2
      class="text-2xl text-center flex justify-center font-bold text-foreground md:text-4xl lg:text-6xl dark:text-slate-300"
    >
      {{ "Blog's" }}
    </h2>

    <div class="grid grid-cols-1 gap-6 md:grid-cols-2 xl:grid-cols-3">
      <article
        v-for="article in articles || []"
        :key="article._path"
        class="group h-full"
      >
        <a
          :href="article._path"
          class="flex h-full flex-col overflow-hidden rounded-3xl border border-slate-200 bg-white shadow-sm transition duration-300 hover:-translate-y-1 hover:shadow-xl dark:border-slate-800 dark:bg-slate-900"
        >
          <div class="relative overflow-hidden">
            <img
              :src="article.image"
              :alt="article.title"
              class="h-56 w-full object-cover object-center transition duration-500 group-hover:scale-105"
              loading="lazy"
              width="600"
              height="320"
            />
            <span
              class="absolute left-4 top-4 rounded-full px-3 py-1 text-xs font-semibold uppercase tracking-[0.2em]"
              :class="article.badgeClass"
            >
              {{ article.typeLabel }}
            </span>
          </div>

          <div class="flex h-full flex-col p-6">
            <div
              class="mb-4 flex items-center justify-between gap-3 text-xs text-slate-400 dark:text-slate-500"
            >
              <span>{{ article.date }}</span>
              <span class="truncate text-right">{{ article.author }}</span>
            </div>

            <h3
              class="line-clamp-2 text-xl font-semibold text-slate-800 dark:text-slate-100"
            >
              {{ article.title }}
            </h3>

            <p
              class="mt-3 line-clamp-3 text-sm leading-6 text-slate-500 dark:text-slate-400"
            >
              {{ article.description }}
            </p>
          </div>
        </a>
      </article>
    </div>
  </section>
</template>
