<script setup>
//Ethan Bell-u25004702

const config = useRuntimeConfig()
const selectedCategory = ref('')

const categories = ['Reviews', 'Analysis', 'History', 'Opinion', 'News', 'Versus']

const apiUrl = computed(() => {
  let url = `${config.public.strapiUrl}/api/blog-posts?populate=*&sort=createdAt:desc`
  if (selectedCategory.value) {
    url += `&filters[category][$eq]=${selectedCategory.value}`
  }
  return url
})

const { data, pending, error, refresh } = await useFetch(apiUrl)

watch(selectedCategory, () => refresh())

const posts = computed(() => {
  console.log('API data:', data.value)
  return data.value?.data || []
})

</script>

<template>
  <div class="container">
    <h1>DC &amp; Marvel Comics Blog</h1>
    <p style="margin-bottom: 20px; color: #555;">The latest posts on your favourite comics universes.</p>

    <div class="filter-section">
      <label for="category">Filter by category:</label>
      <select id="category" v-model="selectedCategory">
        <option value="">All</option>
        <option v-for="cat in categories" :key="cat" :value="cat">{{ cat }}</option>
      </select>
    </div>

    <p v-if="pending" class="message">Loading posts...</p>

    <p v-else-if="error" class="message">
      Could not load posts. Make sure Strapi is running.
    </p>

    <div v-else class="posts-grid">
      <PostCard v-for="post in posts" :key="post.id" :post="post" />
      <p v-if="posts.length === 0" class="message">No posts found.</p>
    </div>
  </div>
</template>