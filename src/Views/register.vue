<template>
<div class="flex items-center justify-center bg-green-100 min-h-screen">

<div class="bg-white p-8 rounded-lg shadow-md w-full max-w-md">

<h2 class="text-xl font-bold text-green-800 mb-6 text-center">{{ t[state.lang].createAccount }}</h2>
<form class="flex flex-col gap-4">
<input v-model="name" type="name" :placeholder="t[state.lang].enterFullNames" required class="border border-gray-300 rounded px-4 py-2 focus:outline-one focus-border-green-600">

<select v-model="gender" class="border border-gray-300 rounded px-4 py-2 focus:outline-one focus-border-green-600" :placeholder="t[state.lang].selectGender">
    <option value="gender">{{ t[state.lang].selectGender }}</option>
    <option value="male">{{ t[state.lang].male }}</option>
    <option value="female">{{ t[state.lang].female }}</option>
    <option value="others">{{ t[state.lang].other }}</option>
</select>
<label for="age"><input v-model="number" type="number" :placeholder="t[state.lang].enterAge" required class="border border-gray-300 rounded px-4 py-2 focus:outline-one focus-border-green-600">
    </label>
<input v-model="email" type="email" :placeholder="t[state.lang].enterEmailAddress" required class="border border-gray-300 rounded px-4 py-2 focus:outline-one focus-border-green-600">
<label for="age"><input v-model="phone" type="phone" :placeholder="t[state.lang].enterPhoneNumber" required class="border border-gray-300 rounded px-4 py-2 focus:outline-one focus-border-green-600">
    </label>
<input v-model="password" type="password" :placeholder="t[state.lang].createPassword" required class="border border-gray-300 rounded px-4 py-2 focus:outline-one focus-border-green-600">
<p class="text-left text-md mt-4 text-gray-600"><input type="checkbox">{{ t[state.lang].rememberMe }}</p>
<button type="submit" class="bg-green-800 text-white py-2 rounded hover:bg-green-700 font-semibold">{{ t[state.lang].register }}</button>

</form>
<p class="text-center text-sm mt-4 text-gray-600">{{ t[state.lang].alreadyHaveAccount }}
    <RouterLink to="/login" class="text-green-700 font-semibold hover:underline">{{ t[state.lang].login }}</RouterLink>

</p>
    
</div>

</div>

</template>

<script>
import { ref } from 'vue'
import { state, t } from '../i18n'

export default {
  name: 'Register',
  setup() {
    const name = ref('')
    const gender = ref('')
    const number = ref('')
    const email = ref('')
    const phone = ref('')
    const password = ref('')

    return {
      name,
      gender,
      number,
      email,
      phone,
      password,
      state,
      t,
    }
  }
}
</script>