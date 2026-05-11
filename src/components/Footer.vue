<template>
  <footer class="bg-gray-200 border-t border-gray-200 py-8 md:py-12 px-4 md:px-8">
    <div class="max-w-[1440px] mx-auto">
      <!-- Верхняя часть с колонками -->
      <div class="flex flex-wrap md:flex-nowrap justify-between mb-8 md:mb-12 gap-6 md:gap-0">
        <!-- Колонка ABOUT -->
        <div class="w-[45%] md:w-auto">
          <h3 class="font-bold text-[14px] md:text-[16px] mb-3 md:mb-4">ABOUT</h3>
          <ul class="space-y-1 md:space-y-2">
            <li><a href="#" class="text-gray-500 text-[12px] md:text-[14px] hover:text-black">About Us</a></li>
            <li><a href="#" class="text-gray-500 text-[12px] md:text-[14px] hover:text-black">Design</a></li>
            <li><a href="#" class="text-gray-500 text-[12px] md:text-[14px] hover:text-black">Sustainability</a></li>
            <li><a href="#" class="text-gray-500 text-[12px] md:text-[14px] hover:text-black">We plant trees</a></li>
            <li><a href="#" class="text-gray-500 text-[12px] md:text-[14px] hover:text-black">Our Story</a></li>
            <li><a href="#" class="text-gray-500 text-[12px] md:text-[14px] hover:text-black">Awards</a></li>
          </ul>
        </div>

        <!-- Колонка HELP -->
        <div class="w-[45%] md:w-auto">
          <h3 class="font-bold text-[14px] md:text-[16px] mb-3 md:mb-4">HELP</h3>
          <ul class="space-y-1 md:space-y-2">
            <li><a href="#" class="text-gray-500 text-[12px] md:text-[14px] hover:text-black">Holiday Offers FAQ</a></li>
            <li><a href="#" class="text-gray-500 text-[12px] md:text-[14px] hover:text-black">FAQ</a></li>
            <li><a href="#" class="text-gray-500 text-[12px] md:text-[14px] hover:text-black">Warranty</a></li>
            <li><a href="#" class="text-gray-500 text-[12px] md:text-[14px] hover:text-black">Shipments</a></li>
            <li><a href="#" class="text-gray-500 text-[12px] md:text-[14px] hover:text-black">Returns & Claims</a></li>
            <li><a href="#" class="text-gray-500 text-[12px] md:text-[14px] hover:text-black">Contact us</a></li>
          </ul>
        </div>

        <!-- Колонка MORE -->
        <div class="w-[45%] md:w-auto">
          <h3 class="font-bold text-[14px] md:text-[16px] mb-3 md:mb-4">MORE</h3>
          <ul class="space-y-1 md:space-y-2">
            <li><a href="#" class="text-gray-500 text-[12px] md:text-[14px] hover:text-black">Where to find us</a></li>
            <li><a href="#" class="text-gray-500 text-[12px] md:text-[14px] hover:text-black">Woodendot Family</a></li>
            <li><a href="#" class="text-gray-500 text-[12px] md:text-[14px] hover:text-black">Press</a></li>
            <li><a href="#" class="text-gray-500 text-[12px] md:text-[14px] hover:text-black">Affiliates</a></li>
            <li><a href="#" class="text-gray-500 text-[12px] md:text-[14px] hover:text-black">Video Lifestyle</a></li>
          </ul>
        </div>

        <!-- Колонка с подпиской -->
        <div class="w-full md:max-w-[300px] mt-4 md:mt-0">
          <p class="text-gray-700 text-[12px] md:text-[14px] mb-3 md:mb-4">Don't miss any news and exclusive offers!</p>
          <input
            type="email"
            placeholder="Newsletter subscription"
            class="w-full border border-gray-300 px-3 md:px-4 py-2 text-[12px] md:text-[14px] focus:outline-none focus:border-black"
          >
        </div>
      </div>

      <!-- Нижняя часть -->
      <div class="flex flex-col md:flex-row justify-between items-center pt-6 md:pt-8 border-t border-gray-200 gap-4 md:gap-0">
        <div class="text-gray-500 text-[11px] md:text-[12px]">
          © Copyright – WOODENDOT 2021
        </div>
        <div class="flex gap-4">
          <img src="/src/images/footer/brands.png" alt="Payment methods" class="h-5 md:h-6">
        </div>
      </div>
    </div>
  </footer>
</template>