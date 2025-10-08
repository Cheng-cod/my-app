<template>
  <footer class="footer">
    <div class="container">
      <div class="footer-content">
        <div class="footer-section">
          <h3>客户服务</h3>
          <a href="#">帮助中心</a>
          <a href="#">联系我们</a>
          <a href="#">售后服务</a>
        </div>
        <div class="footer-section">
          <h3>关于我们</h3>
          <a href="#">公司简介</a>
          <a href="#">招聘信息</a>
          <a href="#">隐私政策</a>
        </div>
        <div class="footer-section">
          <h3>关注我们</h3>
          <a href="#">微信公众号</a>
          <a href="#">微博</a>
          <a href="#">抖音</a>
        </div>
      </div>
      <div class="footer-bottom">
        <p>&copy; 2024 电商商城 版权所有</p>
      </div>
    </div>
  </footer>
</template>

<script>
export default {
  name: 'AppFooter'
}
</script>

<style scoped>
.footer {
  background: #333;
  color: white;
  padding: 40px 0 20px;
}

.footer-content {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 40px;
  margin-bottom: 30px;
}

.footer-section h3 {
  margin-bottom: 15px;
  color: #fff;
}

.footer-section a {
  display: block;
  color: #ccc;
  text-decoration: none;
  margin-bottom: 8px;
}

.footer-section a:hover {
  color: #e4393c;
}

.footer-bottom {
  text-align: center;
  padding-top: 20px;
  border-top: 1px solid #555;
  color: #999;
}
</style>