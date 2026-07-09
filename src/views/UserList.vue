<script setup>
import { ref, onMounted } from 'vue'
import { RouterLink } from 'vue-router'
import axios from 'axios'
import Layout from '../components/Layout.vue'

const users = ref([])

const getUsers = async () => {
  try {
    const response = await axios.get(
      'https://6a4ee214e785c9ef536d30f5.mockapi.io/users'
    )

    users.value = response.data
  } catch (error) {
    console.log(error)
  }
}

// DELETE USER
const deleteUser = async (id) => {
  const confirmDelete = confirm(
    '🌸 Apakah kamu yakin ingin menghapus user ini?'
  )

  if (!confirmDelete) return

  try {
    await axios.delete(
      `https://6a4ee214e785c9ef536d30f5.mockapi.io/users/${id}`
    )

    getUsers()
  } catch (error) {
    console.log(error)
  }
}

onMounted(() => {
  getUsers()
})
</script>

<template>
  <Layout>
    <div class="flex justify-between items-center mb-6">
      <h2 class="text-3xl font-bold text-pink-600">
        🌸 Daftar User
      </h2>

      <RouterLink
        to="/add"
        class="bg-pink-500 hover:bg-pink-600 text-white px-5 py-3 rounded-lg font-semibold transition"
      >
        ➕ Tambah User
      </RouterLink>
    </div>

    <div class="bg-white rounded-xl shadow-lg overflow-hidden">

      <table class="w-full">

        <thead class="bg-pink-500 text-white">
          <tr>
            <th class="p-4">No</th>
            <th class="p-4">Nama</th>
            <th class="p-4">Email</th>
            <th class="p-4">Phone</th>
            <th class="p-4">Aksi</th>
          </tr>
        </thead>

        <tbody>

          <tr
            v-for="(user,index) in users"
            :key="user.id"
            class="border-b hover:bg-pink-50 transition"
          >

            <td class="p-4 text-center text-gray-700">
              {{ index + 1 }}
            </td>

            <td class="p-4 text-gray-800">
              {{ user.name }}
            </td>

            <td class="p-4 text-gray-800">
              {{ user.email }}
            </td>

            <td class="p-4 text-gray-800">
              {{ user.phone }}
            </td>

            <td class="p-4">

              <div class="flex justify-center gap-3">

                <RouterLink
                  :to="`/edit/${user.id}`"
                  class="bg-yellow-400 hover:bg-yellow-500 text-white px-4 py-2 rounded-lg transition"
                >
                  ✏️ Edit
                </RouterLink>

                <button
                  @click="deleteUser(user.id)"
                  class="bg-red-500 hover:bg-red-600 text-white px-4 py-2 rounded-lg transition"
                >
                  🗑️ Hapus
                </button>

              </div>

            </td>

          </tr>

        </tbody>

      </table>

    </div>

  </Layout>
</template>