<template>
  <header class="header">
    <div class="container">
      <div class="logo">
        <h1>Cheng心优选</h1>
      </div>
      <nav class="nav">
        <a href="#" class="nav-item">首页</a>
        <a href="#" class="nav-item">商品分类</a>
        <a href="#" class="nav-item">促销活动</a>
        <a href="#" class="nav-item">会员中心</a>
      </nav>
      <div class="search-bar">
        <input 
          type="text" 
          v-model="searchText"
          placeholder="搜索商品..."
          @input="onSearch"
        >
        <button @click="onSearch">搜索</button>
      </div>
    </div>
  </header>
</template>

<script>
export default {
  name: 'AppHeader',
  data() {
    return {
      searchText: ''
    }
  },
  methods: {
    onSearch() {
      this.$emit('search', this.searchText)
    }
  }
}
</script>

<style scoped>
.header {
  background: #fff;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  position: sticky;
  top: 0;
  z-index: 100;
}

.header .container {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 15px 20px;
}

.logo h1 {
  color: #e4393c;
  font-size: 24px;
}

.nav {
  display: flex;
  gap: 30px;
}

.nav-item {
  text-decoration: none;
  color: #333;
  font-weight: 500;
}

.nav-item:hover {
  color: #e4393c;
}

.search-bar {
  display: flex;
}

.search-bar input {
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px 0 0 4px;
  width: 300px;
}

.search-bar button {
  padding: 8px 16px;
  background: #e4393c;
  color: white;
  border: none;
  border-radius: 0 4px 4px 0;
  cursor: pointer;
}
</style>