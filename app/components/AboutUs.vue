<script lang="ts" setup>
const instructors = [
  {
    id: 1,
    name: "M Nikhil Raj",
    role: "Frontend Developer",
    description:
      "Worked on Functionality . Functionality . Data Store & UI Integration",
    image:
      "https://media-content.ccbp.in/ccbp_prod/media/profile_pic/9231712b-b599-4f81-9b57-12c2cee9885a.jpeg",
  },
  {
    id: 2,
    name: "Ravirala Lokesh",
    role: "Backend Developer",
    description: "User Interface · Responsive Design · Core logics · Authentication",
    image:
      "https://res.cloudinary.com/dfznsskfl/image/upload/v1779276254/WhatsApp_Image_2026-05-20_at_4.53.14_PM_ztw7od.jpg",
  },
];
</script>
<template>
  <section class="md:py-8 py-20 bg-gray-50 w-[100vw] md:w-[78vw]">
    <div class="max-w-6xl mx-auto px-6">
      <h2 class="text-4xl font-bold mb-10 text-center">Our Team</h2>
      <div class="grid sm:grid-cols-2 md:grid-cols-2 gap-8">
        <div
          v-for="instructor in instructors"
          :key="instructor.id"
          class="bg-white rounded-xl shadow-md p-6 text-center hover:scale-105 transition"
        >
          <img
            :src="instructor.image"
            alt="Instructor"
            class="w-24 h-24 rounded-full mx-auto mb-4 object-cover"
          />
          <h3 class="font-semibold">{{ instructor.name }}</h3>
          <p class="text-gray-500 text-sm font-semibold pt-2">
            {{ instructor.role }}
          </p>
          <p class="text-gray-500 text-sm pt-2">{{ instructor.description }}</p>
        </div>
      </div>
    </div>
  </section>
</template>
