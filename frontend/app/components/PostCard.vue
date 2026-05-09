<script setup>
//Ethan Bell-u25004702
defineProps({
  post: Object
})
</script>

<template>
  <NuxtLink 
    v-if="post && post.slug"
    :to="`/post/${post.slug}`" 
    class="post-card"
  >
    <span :class="`universe-tag ${post.universe?.toLowerCase()}`">
      {{ post.universe }}
    </span>
    <h2>{{ post.title }}</h2>
    <p class="author">By {{ post.author }}</p>
    <p class="snippet">{{ post.snippet }}</p>
  </NuxtLink>
</template>