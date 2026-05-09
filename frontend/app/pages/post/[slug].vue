<script setup>
// Ethan Bell-u25004702

const config = useRuntimeConfig()
const route = useRoute()

const { data, error } = await useFetch(
  `${config.public.strapiUrl}/api/blog-posts?filters[slug][$eq]=${route.params.slug}&populate=*`
)

const post = computed(() => data.value?.data?.[0] || null)

function renderBlocks(blocks) {
  if (!blocks || !Array.isArray(blocks)) return ''
  return blocks.map(block => {
    if (block.type === 'paragraph') {
      const text = block.children?.map(c => c.text).join('') || ''
      return `<p>${text}</p>`
    }
    if (block.type === 'heading') {
      const text = block.children?.map(c => c.text).join('') || ''
      return `<h${block.level}>${text}</h${block.level}>`
    }
    if (block.type === 'quote') {
      const text = block.children?.map(c => c.text).join('') || ''
      return `<blockquote>${text}</blockquote>`
    }
    if (block.type === 'list') {
      const items = block.children?.map(item => {
        const text = item.children?.map(c => c.text).join('') || ''
        return `<li>${text}</li>`
      }).join('')
      return block.format === 'ordered' ? `<ol>${items}</ol>` : `<ul>${items}</ul>`
    }
    return ''
  }).join('')
}

const renderedContent = computed(() => {
  if (!post.value?.content) return ''
  return renderBlocks(post.value.content)
})
</script>

<template>
  <div class="post-page">
    <NuxtLink to="/" class="back-link">&larr; Back to all posts</NuxtLink>

    <p v-if="error" class="message">Post not found.</p>
    <p v-else-if="!post" class="message">Loading...</p>

    <template v-else>
      <span :class="`universe-tag ${post.universe?.toLowerCase()}`">
        {{ post.universe }}
      </span>
      <h1 style="margin-top: 10px;">{{ post.title }}</h1>
      <div class="post-meta">
        By {{ post.author }} &middot; {{ post.category }}
      </div>
      <div class="post-content" v-html="renderedContent" />
    </template>
  </div>
</template>