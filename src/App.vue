<script setup lang="ts">
import Header from './components/Header.vue';
const title = "Hi! I'm June";
</script>

<template>
<Header/>

<!-- Hero -->
<section class="container m-auto" id="hero">
  <div class="hero min-h-screen">
  <div class="hero-content text-center">
    <div class="max-w-md">
      <h1 class="text-5xl font-bold">Hello there</h1>
      <p class="py-6">
        Provident cupiditate voluptatem et in. Quaerat fugiat ut assumenda excepturi exercitationem
        quasi. In deleniti eaque aut repudiandae et a id nisi.
      </p>
      <button class="btn btn-primary">Get Started</button>
    </div>
  </div>
</div>
</section>

<!-- About -->
<section class="container m-auto" id="about">
  <div class="hero min-h-screen">
    <div class="content w-5/6 p-4">
      <div class="setion-title w-full p-4 mb-5">
      <h1 class="text-5xl font-bold text-left">About Me</h1>
      </div>
      <div class="flex flex-col-reverse md:flex-row">
        <div class="left w-full md:w-1/2">
          Lorem ipsum dolor sit amet consectetur adipisicing elit. Nihil alias, adipisci ipsa obcaecati cumque, ipsam repellendus aut rem magnam quae, sapiente in. Aspernatur, consequatur sed voluptatibus nulla exercitationem qui blanditiis?
          Omnis ab recusandae quo, facere vero tempora cum nulla animi labore debitis eaque ea et non eligendi doloribus necessitatibus numquam, excepturi rerum? Non fuga obcaecati aliquam ipsum officiis quaerat et.
          Quisquam adipisci, perspiciatis ipsum rem numquam animi voluptatibus nulla sapiente ratione nemo fuga consequuntur accusamus eos ea debitis quas at asperiores explicabo? Suscipit accusantium dolorum eaque, reiciendis ipsam ab officiis!
          Atque quibusdam facere iure eum expedita quod nostrum quas, molestias voluptatem quam magni alias illum rem, eaque quisquam unde modi recusandae perferendis excepturi ut reiciendis maiores sunt aut magnam? Sint.
          Repellendus fuga laudantium blanditiis consequuntur velit ex voluptates officia temporibus soluta sequi consequatur, sapiente dolor, unde voluptatum nulla vero qui praesentium. Quasi doloremque beatae iusto fuga veniam possimus deserunt et
        </div>
        <div class="right w-full md:w-1/2">
          <img src="" alt="Image">
        </div>
      </div>
    </div>
</div>
</section>

<!-- Skills -->
<section class="container m-auto" id="skills">
  <div class="hero min-h-screen">
    <div class="content w-5/6 p-7 bg-base-200 rounded rounded-lg">
      <div class="setion-title w-full my-7">
      <h1 class="text-5xl font-bold text-left">Skills</h1>
      </div>
      <div class="grid grid-cols-3 gap-4">
        <div class="box">
          Frontend
          <div class="flex flex- gap-2 mt-5">
            <p class="bg-mist-900 p-2 rounded text-green-500">Vue.js</p>
            <p class="bg-mist-900 p-2 rounded text-green-500">Tailwind</p>
            <p class="bg-mist-900 p-2 rounded text-green-500">Javascript</p>
          </div>
        </div>
        <div class="box">Backend
          <div class="flex flex- gap-2 mt-5">
            <p class="bg-mist-900 p-2 rounded text-green-500">Laravel</p>
            <p class="bg-mist-900 p-2 rounded text-green-500">MySQL</p>
            <p class="bg-mist-900 p-2 rounded text-green-500">API</p>
          </div>
        </div>
        <div class="box">Tools</div>
      </div>
    </div>
</div>
</section>

</template>

<style scoped>
.box{
  border-radius: 5px;
  padding:20px;
  background-color: black;
}
</style>
