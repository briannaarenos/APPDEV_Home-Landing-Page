<template>
  <div>
    <section class="pb-5 bg-hero">
      <div class="container pt-5">
        <div class="row align-items-center">
          <div class="col-12 col-lg-6 col-md-6 col-sm-12">
            <h1 class="display-4 fw-bold mb-4">
              Welcome to My <br />
              <span class="text-purple">Vue App!</span>
            </h1>
            <svg
              class="my-5"
              width="487"
              height="34"
              viewBox="0 0 487 34"
              fill="none"
              xmlns="http://www.w3.org/2000/svg"
            >
              <path
                d="M4 30C73.6307 10.3798 266.914 -17.0885 483 30"
                stroke="#A78BFA"
                stroke-width="8"
                stroke-linecap="round"
              />
            </svg>
            <button class="btn btn-primary rounded-pill text-white mt-3 px-5 py-3 fw-semibold" @click="$router.push('/login')">
              Get Started
            </button>
          </div>
          <div class="col-12 col-lg-6 col-md-6 col-sm-12">
            <img
              alt="Hero Image"
              class="img-fluid rounded-3"
              src="@/others/vector.png"
            >
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

