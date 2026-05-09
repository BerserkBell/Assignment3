<script setup>
//Ethan Bell-u25004702

    const config = useRuntimeConfig()
    const query = ref('')
    const results = ref([])
    const hasSearched = ref(false)
    const loading = ref(false)

    async function search() {
        if (!query.value.trim()) return

        loading.value = true
        hasSearched.value = true

        try {
            const url = `${config.public.strapiUrl}/api/blog-posts?populate=*` +
            `&filters[$or][0][title][$containsi]=${encodeURIComponent(query.value)}` +
            `&filters[$or][1][author][$containsi]=${encodeURIComponent(query.value)}`

            const data = await $fetch(url)
            results.value = data.data || []
        }
        catch (e) {
            results.value = []
        } 
        finally {
            loading.value = false
        }
    }
</script>

<template>
  <div class="search-container">
    <h1>Search Posts</h1>

    <div class="search-bar">
        <input
            v-model="query"
            type="text"
            placeholder="Search by title or author..."
            @keyup.enter="search"
        />
      <button @click="search">Search</button>
    </div>

    <p v-if="loading" class="message">Searching...</p>

    <template v-else-if="hasSearched">
        <p style="margin-bottom: 15px; font-size: 14px; color: #555;">
            {{ results.length }} result(s) for "{{ query }}"
        </p>

        <NuxtLink
            v-for="post in results"
            :key="post.id"
            :to="`/post/${post.attributes.slug}`"
            class="search-result"
        >

            <h2>{{ post.attributes.title }}</h2>
                <p class="meta">By {{ post.attributes.author }} &middot; {{ post.attributes.universe }} &middot; {{ post.attributes.category }}</p>
        </NuxtLink>

      <p v-if="results.length === 0" class="message">No results found.</p>
      
    </template>
  </div>
</template>