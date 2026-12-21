<script setup lang="ts">
const { locale } = useI18n()
const localePath = useLocalePath()
const cv = useRuntimeConfig().public.cv

const { data: me } = await useAsyncData(
  () => `me-${locale.value}`,
  () => queryCollection(locale.value === 'en' ? 'me_en' : 'me_tr').first(),
)
const { data: socials } = await useSocials()
const { data: projects } = await useProjects()
const { data: experience } = await useExperience()
const { data: posts } = await useBlogPosts()
const { data: publications } = await usePublications()
const { photos } = await usePhotos()

const cvUrl = computed(() => locale.value === 'en' ? cv.en : cv.tr)

const featured = computed(() => {
  const list = projects.value ?? []
  const picked = list.filter(p => p.featured)
  return (picked.length ? picked : list).slice(0, 3)
})
const others = computed(() => (projects.value ?? []).filter(p => !featured.value.includes(p)))
</script>

<template>
  <UPage>
    <UPageBody>
      <UContainer class="lg:mt-36 md:mt-24 mt-24">
        <div class="prose-scale">
          <section v-if="me">
            <h1 class="font-display text-4xl text-highlighted">
              {{ me.title }}
            </h1>
            <p class="mt-1.5 font-display text-xl/snug text-toned italic">
              {{ me.role }}
            </p>
            <p class="mt-2 flex items-center gap-2 text-sm text-muted">
              <span class="relative flex size-2">
                <span class="absolute inline-flex size-full animate-ping rounded-full bg-success/60 motion-reduce:hidden" />
                <span class="relative inline-flex size-2 rounded-full bg-success" />
              </span>
              {{ me.status }}
            </p>

            <div v-if="me.education?.length" class="mt-6 flex gap-6">
              <template v-for="(item, i) in me.education" :key="item.title">
                <span v-if="i" class="w-px shrink-0 bg-(--ui-border)" />
                <div class="min-w-0 flex-1">
                  <p class="font-display text-lg/snug text-highlighted italic">
                    {{ item.title }}
                  </p>
                  <p class="mt-1.5 text-[10.5px]/normal font-medium tracking-[0.14em] text-muted uppercase">
                    {{ item.school }}
                  </p>
                  <p v-if="item.note" class="mt-1.5 text-xs text-dimmed">
                    {{ item.note }}
                  </p>
                </div>
              </template>
            </div>

            <ContentRenderer :value="me" class="mt-6" />

            <div class="mt-4 flex flex-wrap items-center justify-between gap-3">
              <div v-if="socials?.length" class="flex flex-wrap items-center gap-1">
                <UButton
                  v-for="social in socials"
                  :key="social.name"
                  :to="social.url"
                  :icon="social.icon"
                  :aria-label="social.name"
                  target="_blank"
                  rel="noopener noreferrer"
                  color="neutral"
                  variant="link"
                  size="sm"
                />
              </div>
              <UButton
                v-if="cvUrl"
                :to="cvUrl"
                :label="$t('home.downloadCv')"
                icon="i-tabler-download"
                color="neutral"
                variant="outline"
                size="sm"
                external
                download="Kubra-Cetinkaya-CV.pdf"
              />
            </div>
          </section>

          <USeparator class="my-8" />

          <section v-if="projects?.length" id="projeler" class="scroll-mt-20">
            <SectionHeading :title="$t('nav.projects')" :to="localePath('/projects')" />
            <ul class="mt-4 grid gap-4 sm:grid-cols-2">
              <li v-for="(project, i) in featured" :key="project.slug" v-reveal="i % 2">
                <ProjectCard :project="project" />
              </li>
              <li v-if="others.length" v-reveal="1">
                <AllProjectsCard :projects="others" :total="projects.length" />
              </li>
            </ul>
          </section>

          <USeparator class="my-8" />

          <section v-if="posts?.length" id="blog" class="scroll-mt-20">
            <SectionHeading :title="$t('nav.blog')" :to="localePath('/blog')" />
            <ul class="mt-4 flex flex-col gap-4">
              <li v-for="(post, i) in posts.slice(0, 3)" :key="post.path" v-reveal="i">
                <BlogPostItem :post="post" compact />
              </li>
            </ul>
          </section>

          <USeparator class="my-8" />

          <section v-if="publications?.length" id="yayinlar" class="scroll-mt-20">
            <SectionHeading :title="$t('nav.publications')" />
            <ul class="mt-4 flex flex-col gap-5">
              <li v-for="(publication, i) in publications" :key="publication.id" v-reveal="i">
                <PublicationItem :publication="publication" />
              </li>
            </ul>
          </section>

          <USeparator class="my-8" />

          <section v-if="experience?.length" id="deneyim" class="scroll-mt-20">
            <SectionHeading :title="$t('nav.experience')" to="https://www.linkedin.com/in/kubrainy" external link-label="LinkedIn" />
            <ExperienceTimeline :items="experience ?? []" class="mt-5" />
          </section>

          <USeparator class="my-8" />

          <section v-if="photos.length" id="fotograflar" class="scroll-mt-20">
            <SectionHeading :title="$t('nav.photos')" :to="localePath('/photos')" />
            <PhotoGrid :photos="photos.slice(0, 4)" compact class="mt-4" />
            <div class="mt-3 flex justify-end">
              <VscoLink class="text-xs" />
            </div>
          </section>
        </div>
      </UContainer>
    </UPageBody>
  </UPage>
</template>
