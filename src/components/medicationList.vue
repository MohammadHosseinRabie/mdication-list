<template>
  <div
    class="flex items-center justify-between bg-white rounded-2xl shadow-md hover:shadow-xl transition-all duration-300 p-3 border border-gray-100"
  >
    <div class="flex items-center gap-2">
      <button
        class="bg-purple-600 hover:bg-purple-700 text-white p-2 rounded-xl transition-all"
      >
        <i class="fa-solid fa-pen"></i>
      </button>
      <button
        class="bg-gray-100 hover:bg-gray-200 text-gray-600 p-2 rounded-xl transition-all"
      >
        <i class="fa-solid fa-trash"></i>
      </button>
    </div>

    <div class="flex items-center justify-between flex-1 mx-4">
      <div class="flex items-center gap-2 text-gray-700">
        <div
          class="flex items-center gap-1 bg-gray-100 text-sm px-2 py-1 rounded-lg"
        >
          <i class="fa-solid fa-building text-gray-500"></i>
          <span class="font-semibold">شرکت دکتر عبیدی</span>
        </div>
      </div>

      <div
        class="flex items-center gap-1 bg-sky-400 text-white text-sm px-3 py-1 rounded-lg"
      >
        <span class="text-lg font-bold">55</span>
        <span class="text-sm">عدد در بسته</span>
        <i class="fa-solid fa-capsules text-white"></i>
      </div>
    </div>

    <div class="flex items-center gap-3">
      <div class="text-right">
        <h2 class="text-gray-800 font-semibold text-lg">فارمکسیلین</h2>
        <p class="text-gray-400 text-xs font-medium">PROPRANOLOL</p>
      </div>
      <img
        src="https://dummyimage.com/60x60/eee/aaa.png&text=Drug"
        alt="medicine"
        class="w-14 h-14 object-contain"
      />
    </div>
  </div>
</template>
