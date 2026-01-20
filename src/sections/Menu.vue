<style>
    .container-fluid {
        background-image: url(bg-menu.png);
        background-repeat: no-repeat;
        background-size: cover;
        width: 100%;
        height: 100vh;
        backdrop-filter: blur(4px);
    }
    .container-fluid > p{
        font-family: "Dancing Script", cursive;
        color: white;
    }
    .container-fluid h1 {
        font-family: "Nerko One", cursive;
        font-size: clamp(45px, 4vw, 90px);
        color: white;
    }
</style>
<template>
  <div class="container-fluid p-0 text-center py-5">
    <h1 class="m-0">Our Hot Products </h1>
    <p  class="px-5 p-md-0 ">Lorem ipsum dolor sit amet consectetur adipisicing elit. Tempore</p>

    <div
      class="scroll-row d-flex m-0 gap-lg-2 px-lg-5 py-2 justify-content-md-center position-relative"
    >
      <!-- <div 
        v-for="drink in Drinks" 
        :key="drink.id"
        :class="['card-container', {'d-none d-lg-block col-6 col-md-3': !isMobile, 'col-12 col-md-6 justify-content-md-start d-block p-4': isMobile}]"
        >
        <div class="card mx-3 overflow-hidden animate__animated animate__zoomIn" >
          <div class="h-50">
            <img
              :src="drink.image"
              alt=""
              class="w-100 h-100 object-fit-cover"
            />
          </div>
          <div class="card-body text-start position-relative">
            <h5>{{ drink.name }}</h5>
            <p>
              {{ drink.description }}
            </p>
            <div class="d-flex justify-content-between align-items-center">
              <p class="m-0 fw-bold text-brown">${{ drink.price.toFixed(2) }}</p>
              <button class="btn-bg-brown" @click="addToCart(drink)">
                Add to Cart
                <i class="bi bi-cart-plus ms-1"></i>
              </button>
            </div>
          </div>
        </div>
      </div> -->
    </div>
  </div>
</template>

<script>

</script>