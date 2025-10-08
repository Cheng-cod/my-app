<template>
  <div class="carousel">
    <div class="carousel-inner" :style="{ transform: `translateX(-${currentIndex * 100}%)` }">
      <div 
        v-for="banner in banners" 
        :key="banner.id"
        class="carousel-item"
      >
        <img :src="banner.image" :alt="banner.title" class="banner-image">
        <div class="banner-title">{{ banner.title }}</div>
      </div>
    </div>
    <button class="carousel-btn prev" @click="prev">‹</button>
    <button class="carousel-btn next" @click="next">›</button>
    <div class="carousel-dots">
      <span 
        v-for="(banner, index) in banners" 
        :key="banner.id"
        :class="['dot', { active: currentIndex === index }]"
        @click="currentIndex = index"
      ></span>
    </div>
  </div>
</template>

<script>
export default {
  name: 'BannerCarousel',
  props: {
    banners: {
      type: Array,
      required: true
    }
  },
  data() {
    return {
      currentIndex: 0,
      autoPlay: null
    }
  },
  mounted() {
    this.startAutoPlay()
  },
  beforeUnmount() {
    this.stopAutoPlay()
  },
  methods: {
    next() {
      this.currentIndex = (this.currentIndex + 1) % this.banners.length
    },
    prev() {
      this.currentIndex = (this.currentIndex - 1 + this.banners.length) % this.banners.length
    },
    startAutoPlay() {
      this.autoPlay = setInterval(() => {
        this.next()
      }, 3000)
    },
    stopAutoPlay() {
      if (this.autoPlay) {
        clearInterval(this.autoPlay)
      }
    }
  }
}
</script>

<style scoped>
.carousel {
  position: relative;
  overflow: hidden;
  height: 400px;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
}

.carousel-inner {
  display: flex;
  transition: transform 0.5s ease;
}

.carousel-item {
  flex: 0 0 100%;
  position: relative;
}

.banner-image {
  width: 100%;
  height: 400px;
  object-fit: cover;
}

.banner-title {
  position: absolute;
  bottom: 40px;
  left: 50%;
  transform: translateX(-50%);
  color: white;
  font-size: 32px;
  font-weight: bold;
  text-align: center;
  padding: 12px 30px;
  background: linear-gradient(135deg, rgba(228, 57, 60, 0.9) 0%, rgba(192, 53, 55, 0.9) 100%);
  border-radius: 25px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.3);
  text-shadow: 1px 1px 2px rgba(0,0,0,0.5);
  letter-spacing: 1px;
  min-width: 200px;
}

.carousel-btn {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  background: rgba(255,255,255,0.9);
  color: #e4393c;
  border: none;
  padding: 15px 18px;
  cursor: pointer;
  font-size: 24px;
  font-weight: bold;
  border-radius: 50%;
  box-shadow: 0 2px 8px rgba(0,0,0,0.2);
  transition: all 0.3s ease;
}

.carousel-btn:hover {
  background: white;
  transform: translateY(-50%) scale(1.1);
  box-shadow: 0 4px 12px rgba(0,0,0,0.3);
}

.carousel-btn.prev {
  left: 20px;
}

.carousel-btn.next {
  right: 20px;
}

.carousel-dots {
  position: absolute;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 12px;
}

.dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: rgba(255,255,255,0.6);
  cursor: pointer;
  transition: all 0.3s ease;
  border: 2px solid rgba(255,255,255,0.8);
}

.dot.active {
  background: white;
  transform: scale(1.2);
  box-shadow: 0 0 8px rgba(255,255,255,0.8);
}

.dot:hover {
  background: rgba(255,255,255,0.8);
  transform: scale(1.1);
}
</style>