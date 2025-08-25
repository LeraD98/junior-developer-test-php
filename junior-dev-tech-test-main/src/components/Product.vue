<template>
  <div id="product">
    <!-- Add your code here -->
    <p class="text-center">{{ product.product_title }}</p>
    <!-- discount label-->
    <div v-if="product.product_offer_label" class="discount">
      {{ product.product_offer_label }}
  </div>

  <!-- left side-->
    <div class="grid">
      <section class="gallery">
        <div
          v-for="(img, i) in product.media_gallery.slice(0, 4)"
          :key="i"
          class="gallery-item"
        >
          <img
            :src="img.image"
            :alt="img.alt || product.product_title"
            class="gallery-img"
          />
        </div>
      </section>

      <!--right side info-->
      <aside class="info">
        <h1 class="title">{{ product.product_title }}</h1>
        <div>
             <img
            v-for="(img, i) in product.media_gallery.slice(0, 3)"
            :key="'t' + i"
            :src="img.image"
            :alt="img.alt || 'thumb'"
            class="thumb"
          />
        </div>

        <p class="colour"><strong>Colour:</strong> {{ product.product_colour }}</p>

        <div class="price">
          <div class="row">
            <span class="label">Original</span>
            <span class="rrp" v-if="product.rrp">£{{ product.rrp }}</span>
          </div>
          <div class="row">
            <span class="label">Now</span>
            <span class="now">£{{ product.selling_price}}</span>
          </div>
           <div class="save" v-if="savingPercent > 0">| Save {{ savingPercent }}%</div>
        </div>

        <div>
                  <label class="sizes-label">Select Size</label>
          <div class="size-grid">
            <button
              v-for="size in product.product_size_labels"
              :key="size"
              type="button"
              class="size-btn"
              :class="{ active: selectedSize === size }"
              :aria-pressed="selectedSize === size"
              @click="selectedSize = size"
            >
              {{ size }}
            </button>
          </div>  
          <button>Add To Bag</button>
        </div>

        <section class="description">
          <h3>Description</h3>
          <p class="productdesc"></p>{{ product.product_description }}</p>
          <div class="bullets" v-html="product.product_bulletpoints"></div>
          <p class="sku">Product Code: {{ product.product_sku }}</p>
        </section>

         <section
          class="alt-colours"
          v-if="product.alternative_colours && product.alternative_colours.length"
        >
          <p class="alt-title">Other Colours</p>
          <div class="alt-list">
            <a
              class="alt-item"
              v-for="(alt, i) in product.alternative_colours"
              :key="'alt' + i"
              :href="alt.url"
              :title="alt.alt_text"
            >
              <img :src="alt.image" :alt="alt.alt_text" />
            </a>
          </div>
        </section>

      </aside>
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
      // Add any other data properties you need
      
    }
  },
  // Any Vue lifecycle hooks and custom JavaScript code can be added here
}
</script>

<style scoped lang="scss">
// Styling to be added here if needed. SASS is allowed if preferred
.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 12px;
}

.gallery {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
}
.gallery-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}
.gallery-item {
  background: #f6f6f6;
  border-radius: 6px;
  overflow: hidden;
  aspect-ratio: 1 / 1;
}

.info {
  display: grid;
  align-content: start;
  gap: 14px;
  aspect-ratio: 1 / 1;
}
.thumb {
  width: 40px;
  height: 40px;
  object-fit: cover;
  border-radius: 6px;
  border: 1px solid var(--border);
  margin-right: 8px;
  background: #fafafa;
}
.discount {
  font-size: 0.9rem;
  border-left: 3px solid #e37;
  padding: 6px 10px;
  margin: 6px 0 12px;
}
.colour {
  font-size: 14px;
  margin: 0;
  color: var(--ink-soft);
}


</style>
