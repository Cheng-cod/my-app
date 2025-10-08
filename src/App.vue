<template>
  <div id="app">
    <AppHeader @search="handleSearch" />
    <BannerCarousel :banners="banners" />
    <main class="main-content">
      <div class="container">
        <h2>热门商品</h2>
        <div class="product-grid">
          <ProductCard 
            v-for="product in filteredProducts" 
            :key="product.id"
            :product="product"
          />
        </div>
      </div>
    </main>
    <AppFooter />
  </div>
</template>

<script>
import AppHeader from './components/AppHeader.vue'
import BannerCarousel from './components/BannerCarousel.vue'
import ProductCard from './components/ProductCard.vue'
import AppFooter from './components/AppFooter.vue'

export default {
  name: 'App',
  components: {
    AppHeader,
    BannerCarousel,
    ProductCard,
    AppFooter
  },
  data() {
    return {
      searchQuery: '',
      banners: [
        { 
          id: 1, 
          image: 'https://picsum.photos/1200/400?random=1', 
          title: '春季大促' 
        },
        { 
          id: 2, 
          image: 'https://picsum.photos/1200/400?random=2', 
          title: '新品上市' 
        },
        { 
          id: 3, 
          image: 'https://picsum.photos/1200/400?random=3', 
          title: '限时折扣' 
        }
      ],
      products: [
        {
          id: 1,
          name: '无线蓝牙耳机',
          price: 299,
          originalPrice: 399,
          image: 'https://picsum.photos/300/200?random=4',
          rating: 4.5
        },
        {
          id: 2,
          name: '智能手机',
          price: 1999,
          originalPrice: 2399,
          image: 'https://picsum.photos/300/200?random=5',
          rating: 4.8
        },
        {
          id: 3,
          name: '笔记本电脑',
          price: 5999,
          originalPrice: 6999,
          image: 'https://picsum.photos/300/200?random=6',
          rating: 4.7
        },
        {
          id: 4,
          name: '智能手表',
          price: 899,
          originalPrice: 1099,
          image: 'https://picsum.photos/300/200?random=7',
          rating: 4.3
        }
      ]
    }
  },
  computed: {
    filteredProducts() {
      if (!this.searchQuery) return this.products
      return this.products.filter(product => 
        product.name.toLowerCase().includes(this.searchQuery.toLowerCase())
      )
    }
  },
  methods: {
    handleSearch(query) {
      this.searchQuery = query
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Arial', sans-serif;
  line-height: 1.6;
  color: #333;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.main-content {
  padding: 40px 0;
  background: #f8f9fa;
}

h2 {
  color: #333;
  margin-bottom: 20px;
  font-size: 28px;
}
</style>