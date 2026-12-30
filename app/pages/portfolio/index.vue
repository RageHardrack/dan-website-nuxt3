<script setup lang="ts">
import { filterProjectOptions } from '~/interfaces';

const { locale } = useI18n();

const { data, status, refresh, error } = await useLazyAsyncData(
  'portfolio-page',
  () => fetchPortfolioPage(locale.value),
  { watch: [locale] },
);

const filterSelected = ref('');

const filteredProjects = computed(() => {
  const projects = data.value?.projects || [];
  if (!filterSelected.value) return projects;

  return projects.filter((project: any) =>
    (project.properties?.Tags || project.Tags)?.includes(filterSelected.value),
  );
});

definePageMeta({
  title: 'Portfolio',
});
</script>

<template>
  <LoadingPage
    :loadMessage="$t('portfolio.loading')"
    v-if="status === 'pending'"
  />

  <ErrorMessage
    v-else-if="status === 'error' || Boolean(error) || data?.hasError"
    @retry="refresh"
  />

  <section v-else class="flex flex-col space-y-5">
    <header class="flex flex-col-reverse justify-between lg:flex-row">
      <div class="w-full lg:w-3/4">
        <Markdown :content="data?.content || []" />
      </div>
      <picture
        class="flex items-center justify-center w-full pb-4 overflow-hidden lg:w-1/4 lg:p-4"
      >
        <img
          src="~/assets/img/perfil.jpg"
          alt="Daniel Colmenares"
          class="border-4 rounded-full aspect-square w-52 h-52 border-gold"
        />
      </picture>
    </header>

    <section class="flex flex-col space-y-4">
      <Heading2>{{ $t('portfolio.projects') }}</Heading2>

      <FilterOptions
        :filterOptions="Object.values(filterProjectOptions)"
        v-model="filterSelected"
      />

      <Grid size="lg">
        <CardProject
          v-for="project in filteredProjects"
          :key="project.id"
          :projectProps="(project as any).properties || project"
        />
      </Grid>
    </section>
  </section>
</template>
