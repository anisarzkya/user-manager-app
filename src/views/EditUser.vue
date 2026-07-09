<script setup>
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import axios from 'axios'
import Layout from '../components/Layout.vue'

const route = useRoute()
const router = useRouter()

const name = ref('')
const email = ref('')
const phone = ref('')

const getUser = async () => {
  const response = await axios.get(
    `https://6a4ee214e785c9ef536d30f5.mockapi.io/users/${route.params.id}`
  )

  name.value = response.data.name
  email.value = response.data.email
  phone.value = response.data.phone
}

const updateUser = async () => {
  await axios.put(
    `https://6a4ee214e785c9ef536d30f5.mockapi.io/users/${route.params.id}`,
    {
      name: name.value,
      email: email.value,
      phone: phone.value
    }
  )

  router.push('/')
}

onMounted(() => {
  getUser()
})
</script>

<template>
  <Layout>

    <div class="max-w-xl mx-auto">

      <div class="bg-white rounded-2xl shadow-xl p-8">

        <h1 class="text-4xl font-bold text-center text-pink-600 mb-8">
          🌸 Edit User
        </h1>

        <form @submit.prevent="updateUser">

          <div class="mb-5">
            <label class="block mb-2 font-semibold">
              Nama
            </label>

            <input
              v-model="name"
              type="text"
              class="w-full border-2 border-pink-300 rounded-xl p-3 focus:border-pink-500 outline-none"
            >
          </div>

          <div class="mb-5">
            <label class="block mb-2 font-semibold">
              Email
            </label>

            <input
              v-model="email"
              type="email"
              class="w-full border-2 border-pink-300 rounded-xl p-3 focus:border-pink-500 outline-none"
            >
          </div>

          <div class="mb-7">
            <label class="block mb-2 font-semibold">
              Phone
            </label>

            <input
              v-model="phone"
              type="text"
              class="w-full border-2 border-pink-300 rounded-xl p-3 focus:border-pink-500 outline-none"
            >
          </div>

          <button
            class="w-full bg-pink-500 hover:bg-pink-600 text-white font-bold py-3 rounded-xl transition"
          >
            💖 Update User
          </button>

        </form>

      </div>

    </div>

  </Layout>
</template>