<template>
    
  <div class="min-h-screen flex flex-col items-center justify-center px-6 text-center">

    <!-- Logo -->
    <img src="/logo.png" class="h-12 mb-6" />

    <!-- Card -->
    <div class="max-w-md w-full space-y-6 bg-white shadow-lg rounded-2xl p-8">

      <h1 class="text-2xl font-bold text-yellow-600">
        Seu orçamento está pronto!
      </h1>

      <p class="text-gray-600">
        Com base nas suas respostas, o valor estimado para sua declaração é:
      </p>

      <div class="text-4xl font-bold text-green-600">
        {{ formattedValue }}
      </div>

      <p class="text-sm text-gray-500">
        * Este valor é uma estimativa e poderá sofrer ajustes após análise detalhada da contadora.
      </p>

      <p class="text-gray-700 font-medium">
        Você pode dar continuidade agora mesmo 👇
      </p>

      <a
        :href="`https://wa.me/5591982173669?text=${encodeURIComponent(`Olá, recebi meu orçamento de ${formattedValue} e gostaria de dar continuidade!`)}`"
        target="_blank"
      >
        <UButton
          block
          size="lg"
          class="bg-green-500 text-white hover:bg-green-600"
        >
          Quero continuar pelo WhatsApp
        </UButton>
      </a>

    </div>

  </div>
</template>

<script setup lang="ts">
    const route = useRoute()
    
    const value = route.query.value

    if (!value) {
        // Redireciona para a página de orçamento se o valor não estiver presente
        navigateTo('/budgets')
    }

    const formattedValue = computed(() => {
        return Number(value).toLocaleString('pt-BR', {
            style: 'currency',
            currency: 'BRL'
        })
    })

    useHead({
        title: 'Resultado do Orçamento | IRPF',
        link: [
            { rel: 'icon', type: 'image/png', href: '/favicon.png' }
        ]
    })
</script>