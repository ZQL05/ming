<script setup>
const scrollToTop = () => {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}
</script>

<template>
  <footer class="footer">
    <div class="container">
      <div class="footer__grid">
        <div class="footer__brand">
          <div class="footer__logo">
            <span class="footer__logo-icon">🏠</span>
            <span class="footer__logo-text">小闵到家</span>
          </div>
          <p class="footer__desc">
            专业家政服务品牌，致力于为千万家庭提供<br />
            安心、贴心、省心的一站式家庭服务解决方案。
          </p>
        </div>

        <div class="footer__col">
          <h4 class="footer__title">服务项目</h4>
          <ul class="footer__links">
            <li><a href="#services" @click.prevent="document.querySelector('#services')?.scrollIntoView({ behavior: 'smooth' })">家庭保洁</a></li>
            <li><a href="#services" @click.prevent="document.querySelector('#services')?.scrollIntoView({ behavior: 'smooth' })">月嫂服务</a></li>
            <li><a href="#services" @click.prevent="document.querySelector('#services')?.scrollIntoView({ behavior: 'smooth' })">育儿嫂</a></li>
            <li><a href="#services" @click.prevent="document.querySelector('#services')?.scrollIntoView({ behavior: 'smooth' })">养老护理</a></li>
            <li><a href="#services" @click.prevent="document.querySelector('#services')?.scrollIntoView({ behavior: 'smooth' })">家电清洗</a></li>
          </ul>
        </div>

        <div class="footer__col">
          <h4 class="footer__title">快速链接</h4>
          <ul class="footer__links">
            <li><a href="#about" @click.prevent="document.querySelector('#about')?.scrollIntoView({ behavior: 'smooth' })">关于我们</a></li>
            <li><a href="#pricing" @click.prevent="document.querySelector('#pricing')?.scrollIntoView({ behavior: 'smooth' })">服务价格</a></li>
            <li><a href="#testimonials" @click.prevent="document.querySelector('#testimonials')?.scrollIntoView({ behavior: 'smooth' })">客户评价</a></li>
            <li><a href="#contact" @click.prevent="document.querySelector('#contact')?.scrollIntoView({ behavior: 'smooth' })">预约咨询</a></li>
          </ul>
        </div>

        <div class="footer__col">
          <h4 class="footer__title">联系方式</h4>
          <ul class="footer__links">
            <li>📞 400-888-8888</li>
            <li>📱 138-0000-8888</li>
            <li>📍 上海市闵行区漕宝路888号</li>
            <li>⏰ 8:00 - 20:00</li>
          </ul>
        </div>
      </div>

      <div class="footer__bottom">
        <p>&copy; 2016-{{ new Date().getFullYear() }} 小闵到家 All Rights Reserved.</p>
        <button class="footer__back-top" @click="scrollToTop" aria-label="回到顶部">
          ↑ 返回顶部
        </button>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background: #1f2937;
  color: #d1d5db;
  padding: 64px 0 0;
}

.footer__grid {
  display: grid;
  grid-template-columns: 1.5fr 1fr 1fr 1fr;
  gap: 40px;
  padding-bottom: 40px;
  border-bottom: 1px solid #374151;
}

.footer__logo {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 16px;
}

.footer__logo-icon {
  font-size: 1.5rem;
}

.footer__logo-text {
  font-size: 1.25rem;
  font-weight: 700;
  background: linear-gradient(135deg, var(--color-primary), var(--color-primary-light));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.footer__desc {
  font-size: 0.875rem;
  line-height: 1.7;
  color: #9ca3af;
}

.footer__title {
  font-size: 1rem;
  font-weight: 600;
  color: var(--color-white);
  margin-bottom: 20px;
}

.footer__links {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.footer__links a {
  font-size: 0.875rem;
  color: #9ca3af;
  transition: color 0.2s ease;
  cursor: pointer;
}

.footer__links a:hover {
  color: var(--color-primary);
}

.footer__links li {
  font-size: 0.875rem;
}

.footer__bottom {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 24px 0;
  font-size: 0.8125rem;
  color: #6b7280;
}

.footer__back-top {
  background: none;
  color: var(--color-primary-light);
  font-size: 0.8125rem;
  transition: color 0.2s ease;
  padding: 4px 8px;
}

.footer__back-top:hover {
  color: var(--color-primary);
}

@media (max-width: 768px) {
  .footer__grid {
    grid-template-columns: 1fr;
    gap: 32px;
  }

  .footer__bottom {
    flex-direction: column;
    gap: 12px;
    text-align: center;
  }
}

@media (min-width: 769px) and (max-width: 1024px) {
  .footer__grid {
    grid-template-columns: 1fr 1fr;
  }
}
</style>
