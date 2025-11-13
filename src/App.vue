<script setup lang="js">
import Main from "./components/main.vue";
import MedicationList from "./components/medicationList.vue";
import Sidebar from "./components/sidebar.vue";
</script>

<template>
  <div
    class="flex flex-row h-lvh bg-linear-to-br from-blue-50 via-purple-50 to-pink-50"
    dir="rtl"
  >
    <Sidebar />
    <div class="w-dvw p-12">
      <div dir="rtl" class="flex justify-between pb-12">
        <div class="text-violet-950">
          <p>علیرضا محمدی</p>
          <span>0937 622 0110</span>
        </div>
        <div class="text-violet-950">
          <h1 class="text-3xl">+noskheh</h1>
        </div>
        <div class="flex gap-6">
          <i class="pi pi-user" style="font-size: 2.5rem"></i>
          <i class="pi pi-power-off" style="font-size: 2.5rem"></i>
        </div>
      </div>
      <div class="flex flex-col gap-4">
        <Main />
        <MedicationList />
      </div>
    </div>
  </div>
</template>