<template>
  <div class="bg-white rounded-2xl p-6 shadow ">
    <div class="flex justify-between items-center">
      <div class="flex items-center">
        <i
          class="pi pi-chevron-right text-violet-950 font-light"
          style="font-size: 3rem"
        ></i>
        <span class="flex flex-col gap-1">
          <p class="text-4xl">لیست داروها</p>
          <p class="tracking-widest text-xl font-thin">list of medications</p>
        </span>
      </div>
      <div class="p-6">
        <i class="pi pi-filter" style="font-size: 2rem"></i>
      </div>
    </div>
    <div class="flex justify-between">
      <div class="flex gap-4">
        <div class="relative w-full max-w-sm">
          <input
            v-model="value"
            type="text"
            id="drug-name"
            placeholder=" "
            class="peer block w-full rounded-lg border border-gray-300 bg-transparent px-3 pt-5 pb-2 text-right text-gray-900 focus:border-blue-500 focus:ring-0 focus:outline-none"
          />
          <label
            for="drug-name"
            class="absolute right-3 top-2.5 text-gray-500 duration-200 transform -translate-y-1/2 scale-100 peer-placeholder-shown:top-1/2 peer-placeholder-shown:scale-100 peer-placeholder-shown:text-gray-400 peer-focus:top-2 peer-focus:scale-90 peer-focus:text-blue-500 bg-white px-1"
          >
            نام دارو
          </label>
        </div>
        <div class="relative w-3xs">
          <select
            v-model="selected"
            id="company"
            class="peer block w-3xs appearance-none rounded-lg border border-gray-300 bg-transparent px-3 pt-5 pb-2 text-right text-gray-900 focus:border-blue-500 focus:ring-0 focus:outline-none"
          >
            <option disabled value="">انتخاب کنید</option>
            <option>دکتر عبیدی</option>
            <option>الحاوی</option>
            <option>داروسازی سینا</option>
            <option>رازی</option>
          </select>

          <label
            for="company"
            class="absolute right-3 top-2.5 text-gray-500 duration-200 transform -translate-y-1/2 scale-100 peer-placeholder-shown:top-1/2 peer-placeholder-shown:scale-100 peer-placeholder-shown:text-gray-400 peer-focus:top-2 peer-focus:scale-90 peer-focus:text-blue-500 bg-white px-1"
          >
            شرکت سازنده
          </label>

          <svg
            class="pointer-events-none absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-gray-400"
            xmlns="http://www.w3.org/2000/svg"
            fill="none"
            viewBox="0 0 24 24"
            stroke="currentColor"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M19 9l-7 7-7-7"
            />
          </svg>
        </div>
      </div>
      <div class="flex gap-3">
        <div>
          <i class="pi pi-times text-4xl text-gray-500 p-3"></i>
        </div>
        <div>
          <i
            class="pi pi-check p-3 rounded-xl text-4xl bg-indigo-800 text-white"
          ></i>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const value = ref("قرص پروپرانول ۲۰ میلی‌گرم");
const selected = ref("دکتر عبیدی");
</script>

<style scoped>
input,
label {
  direction: rtl;
  font-family: Vazirmatn, sans-serif;
}
select,
label {
  direction: rtl;
  font-family: Vazirmatn, sans-serif;
}

select::-ms-expand {
  display: none;
}
</style>