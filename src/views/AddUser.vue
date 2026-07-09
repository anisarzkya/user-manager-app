<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import axios from 'axios'
import Layout from '../components/Layout.vue'

const router = useRouter()

const name = ref('')
const email = ref('')
const phone = ref('')

const saveUser = async () => {
  try {
    await axios.post(
      'https://6a4ee214e785c9ef536d30f5.mockapi.io/users',
      {
        name: name.value,
        email: email.value,
        phone: phone.value,
      }
    )

    router.push('/')
  } catch (error) {
    console.log(error)
  }
}
</script>

<template>
  <Layout>
    <h2 class="text-3xl font-bold text-gray-800 mb-6">
      Tambah User
    </h2>

    <form
      @submit.prevent="saveUser"
      class="bg-white shadow-lg rounded-lg p-6"
    >
      <div class="mb-4">
        <label class="block mb-2 font-semibold">
          Nama
        </label>

        <input
          v-model="name"
          type="text"
          class="w-full border rounded-lg p-3"
          required
        />
      </div>

      <div class="mb-4">
        <label class="block mb-2 font-semibold">
          Email
        </label>

        <input
          v-model="email"
          type="email"
          class="w-full border rounded-lg p-3"
          required
        />
      </div>

      <div class="mb-6">
        <label class="block mb-2 font-semibold">
          Phone
        </label>

        <input
          v-model="phone"
          type="text"
          class="w-full border rounded-lg p-3"
          required
        />
      </div>

      <button
        class="bg-blue-600 hover:bg-blue-700 text-white px-6 py-3 rounded-lg"
      >
        Simpan
      </button>
    </form>
  </Layout>
</template>