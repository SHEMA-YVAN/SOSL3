<template>
<div class="flex items-center justify-center bg-green-100 min-h-screen">

<div class="bg-white p-8 rounded-lg shadow-md w-full max-w-md">

<h2 class="text-xl font-bold text-green-800 mb-6 text-center">{{ t[state.lang].loginTitle }}</h2>
<form class="flex flex-col gap-4">
<input v-model="email" type="email" :placeholder="t[state.lang].enterEmail" required class="border border-gray-300 rounded px-4 py-2 focus:outline-one focus-border-green-600">
<input v-model="password" type="password" :placeholder="t[state.lang].enterPassword" required class="border border-gray-300 rounded px-4 py-2 focus:outline-one focus-border-green-600">
<button type="submit" class="bg-green-800 text-white py-2 rounded hover:bg-green-700 font-semibold">{{ t[state.lang].signIn }}</button>


</form>
<p class="text-center text-sm mt-4 text-gray-600">{{ t[state.lang].dontHaveAccount }}
    <RouterLink to="/register" class="text-green-700 font-semibold hover:underline">{{ t[state.lang].register }}</RouterLink>

</p>
    
</div>

</div>

</template>

<script>
import { ref } from 'vue'
import { state, t } from '../i18n'

export default {
  name: 'Login',
  setup() {
    const email = ref('')
    const password = ref('')

    return {
      email,
      password,
      state,
      t,
    }
  }
}
</script>