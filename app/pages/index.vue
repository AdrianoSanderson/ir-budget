<template>
  <UHeader :toggle=false class="bg-primary-50">
    <template #title>
      <img class="h-10 w-auto" src="/logo.png" />
    </template>
  </UHeader>

  <UPageHero
    headline="Evite problemas"
    title="Faça sua declaração de imposto de renda com a contadora Fernanda Fernandes"
    description="Conte comigo para fazer sua declaração de imposto de renda de forma rápida, fácil e sem erros. Com minha experiência e conhecimento, posso garantir que sua declaração seja feita corretamente, evitando problemas com a Receita Federal e garantindo que você pague apenas o que deve."
    :links="links"
    :ui="{
      container: 'py-10 sm:py-16 lg:py-12',
      headline: 'text-primary-800 text-3xl sm:text-6xl',
      title: 'text-black',
      description: 'text-gray-600',
    }"
  />
</template>

<script setup lang="ts">
  import type { ButtonProps } from '@nuxt/ui'

  const links = ref<ButtonProps[]>([
    {
      label: 'Falar no WhatsApp',
      to: 'https://wa.me/5591982173669',
      class: 'bg-green-500 text-white hover:bg-green-600',
      target: '_blank',
    },
    {
      label: 'Fazer meu orçamento',
      to: '/budgets',
      class: 'bg-yellow-500 text-black hover:bg-primary-400',
      variant: 'subtle',
      trailingIcon: 'i-lucide-arrow-right'
    }
  ])

  useHead({
    title: 'FF Contabilidade | IRPF',
    link: [
      { rel: 'icon', type: 'image/png', href: '/favicon.png' }
    ]
  })
</script>