<template>
   <div class="container mx-auto py-20">
      <h1 class="text-3xl font-semibold mb-6">Upload Project</h1>
      <p class="mb-4">
         Halaman upload proyek (placeholder). Tambahkan form upload di sini.
      </p>
      <button
         @click="$router.push('/')"
         class="bg-orange-button hover:bg-green-button text-white font-semibold px-6 py-2 rounded-full"
      >
         Kembali ke Beranda
      </button>
   </div>
</template>

<script>
export default {
   name: "UploadPage",
};
</script>
