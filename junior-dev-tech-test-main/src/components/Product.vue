<template>
  <div id="product">
    <!-- Add your code here -->
    <p class="text-center">{{ product.product_title }}</p>
    <!-- discount label-->
    <div v-if="product.product_offer_label" class="offer-text small">
      {{ product.product_offer_label }}
  </div>

  <!-- left side-->
      <div class="container"> 
      <div class="row justify-content-center"> 
        <div class="col-md-12 col-lg-7"> 
          <div class="row g-3 mb-4"> 
            <div
              v-for="(img, i) in product.media_gallery.slice(0, 4)"
              :key="i"
              class="col-sm-12 col-md-6" 
            >
              <img
                :src="img.image"
                :alt="img.alt || product.product_title"
                class="img-fluid rounded" 
              />
            </div>
          </div>
        </div>

      <!--right side info-->
      <aside class="col-md-12 col-lg-4">
        <h1 class="h5 fw-bold">{{ product.product_title }}</h1>
        <div class="d-flex gap-2 mb-2">
             <img
            v-for="(img, i) in product.media_gallery.slice(0, 3)"
            :key="'t' + i"
            :src="img.image"
            :alt="img.alt || 'thumb'"
            class="border rounded"
            width="44"
            height="44"
            style="object-fit:cover"
          />
        </div>

        <p class="colour"><strong>Colour:</strong> {{ product.product_colour }}</p>

        <!--price-->
         <div class=" p-3 mb-2 d-flex align-items-start justify-content-between price-box"> 
            <div>Original<br /><span class="text-decoration-line-through">£{{ product.rrp }}</span></div>
            <div>Now<br /><span class="fw-bold text-danger">£{{ product.selling_price }}</span></div> 
            <div v-if="savingPercent > 0" class="text-danger"> | Save {{ savingPercent }}% |</div>
          </div>


        
<!--Sizes-->
        <div class="my-3">
                  <label class="text-muted small mb-2">Select Size</label>
          <div class="d-flex flex-wrap gap-2">
            <button
              v-for="size in product.product_size_labels"
              :key="size"
              type="button"
              class="btn btn-outline-secondary size-button"
              :class="selectedSize === size ? 'btn-dark active' : 'btn-outline-secondary'"
              :aria-pressed="selectedSize === size"
              @click="selectedSize = size"
            >
              {{ size }}
            </button>
          </div>  
          <button type="button" class="btn btn-dark w-100 rounded-pill"
          :disabled="!selectedSize"
          @click="addToBag"
          >Add To Bag</button>
        </div>

        <section class="mt-4">
          <h3 class="h6">Description</h3>
          <p class="small">{{ product.product_description }}</p>
          <div class="small" v-html="product.product_bulletpoints"></div>
          <p class="small">
              <strong>Product Code:</strong> <span class="text-muted">{{ product.product_sku }}</span> 
            </p>
        </section>

         <section
          class="mt-3"
          v-if="product.alternative_colours && product.alternative_colours.length"
        >
          <p class="small">Other Colours</p>
          <div class="d-flex gap-2">
            <a
              class="border rounded"
              v-for="(alt, i) in product.alternative_colours"
              :key="'alt' + i"
              :href="alt.url"
              :title="alt.alt_text"
            >
               <img
                  :src="alt.image"
                  :alt="alt.alt_text"
                  width="50"
                  height="50"
                  class="img-fluid" 
                  style="object-fit:cover" 
                />
            </a>
          </div>
        </section>

      </aside>
    </div>
      </div>
  </div>
</template>

<script>
import product from './data/product.json'

export default {
  name: 'ProductPage',
  data() {
    return {
      product: product,
      selectedSize: null,
      // Add any other data properties you need
    }
  },
  computed: {
    savingPercent() {
      const rrp = Number(this.product.rrp)
      const now = Number(this.product.selling_price)
      if (!rrp || !now || now >= rrp) return 0
      return Math.round(((rrp - now) / rrp) * 100)
    }
  }, methods: {
    addToBag() {
      if (this.selectedSize) {
        alert(`You have selected size: ${this.selectedSize}`)
      }
    }
  }
  // Any Vue lifecycle hooks and custom JavaScript code can be added here
  
}
</script>

<style scoped lang="scss">
// Styling to be added here if needed. SASS is allowed if preferred

.offer-text { 
  border-left: 4px solid #c33;
  padding-left: 6px;
}

.size-button { 
  min-width: 60px;
  min-height: 40px;
}

</style>
