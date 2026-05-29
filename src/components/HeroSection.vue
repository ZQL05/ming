<script setup>
const scrollToServices = () => {
  const el = document.querySelector('#services')
  if (el) el.scrollIntoView({ behavior: 'smooth' })
}

const scrollToContact = () => {
  const el = document.querySelector('#contact')
  if (el) el.scrollIntoView({ behavior: 'smooth' })
}
</script>

<template>
  <section id="hero" class="hero">
    <div class="hero__bg"></div>
    <div class="hero__overlay"></div>
    <div class="container hero__content">
      <div class="hero__badge">专业 · 贴心 · 值得信赖</div>
      <h1 class="hero__title">
        <span class="hero__title-main">小闵到家</span>
        <span class="hero__title-sub">让家更温暖</span>
      </h1>
      <p class="hero__desc">
        专业家政服务品牌，提供保洁、月嫂、育儿、养老护理等一站式家庭服务。
        严格的人员筛选与培训体系，为每个家庭提供安心、贴心的服务体验。
      </p>
      <div class="hero__actions">
        <button class="btn btn-primary" @click="scrollToContact">
          立即预约
          <span class="hero__arrow">→</span>
        </button>
        <button class="btn btn-outline hero__btn-outline" @click="scrollToServices">
          查看服务
        </button>
      </div>
      <div class="hero__stats">
        <div class="hero__stat">
          <span class="hero__stat-num">5000+</span>
          <span class="hero__stat-label">服务家庭</span>
        </div>
        <div class="hero__stat">
          <span class="hero__stat-num">98%</span>
          <span class="hero__stat-label">客户满意率</span>
        </div>
        <div class="hero__stat">
          <span class="hero__stat-num">2000+</span>
          <span class="hero__stat-label">专业服务人员</span>
        </div>
        <div class="hero__stat">
          <span class="hero__stat-num">10年</span>
          <span class="hero__stat-label">行业经验</span>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  overflow: hidden;
}

.hero__bg {
  position: absolute;
  inset: 0;
  background:
    linear-gradient(135deg, #fef3c7 0%, #fde68a 30%, #fbbf24 60%, #f59e0b 100%);
  z-index: 0;
}

.hero__bg::before {
  content: '';
  position: absolute;
  inset: 0;
  background:
    radial-gradient(circle at 20% 80%, rgba(255,255,255,0.4) 0%, transparent 50%),
    radial-gradient(circle at 80% 20%, rgba(255,255,255,0.3) 0%, transparent 50%);
}

.hero__overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to bottom,
    transparent 60%,
    rgba(255, 255, 255, 0.8) 100%
  );
  z-index: 1;
}

.hero__content {
  position: relative;
  z-index: 2;
  text-align: center;
  padding-top: var(--nav-height);
}

.hero__badge {
  display: inline-block;
  padding: 8px 20px;
  background: rgba(255, 255, 255, 0.3);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.5);
  border-radius: var(--radius-full);
  font-size: 0.875rem;
  color: #92400e;
  font-weight: 500;
  margin-bottom: 24px;
}

.hero__title {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 24px;
}

.hero__title-main {
  font-size: 4rem;
  font-weight: 800;
  background: linear-gradient(135deg, #92400e, #d97706, #92400e);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  letter-spacing: 4px;
}

.hero__title-sub {
  font-size: 1.5rem;
  font-weight: 400;
  color: #92400e;
  letter-spacing: 8px;
}

.hero__desc {
  max-width: 640px;
  margin: 0 auto 36px;
  font-size: 1.125rem;
  color: #78350f;
  line-height: 1.8;
}

.hero__actions {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;
  margin-bottom: 64px;
}

.hero__arrow {
  font-size: 1.25rem;
  transition: transform 0.3s ease;
}

.btn-primary:hover .hero__arrow {
  transform: translateX(4px);
}

.hero__btn-outline {
  border-color: #92400e;
  color: #92400e;
}

.hero__btn-outline:hover {
  background: #92400e;
  color: white;
}

.hero__stats {
  display: flex;
  justify-content: center;
  gap: 48px;
  flex-wrap: wrap;
}

.hero__stat {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
}

.hero__stat-num {
  font-size: 2rem;
  font-weight: 800;
  color: #92400e;
}

.hero__stat-label {
  font-size: 0.9rem;
  color: #a16207;
}

@media (max-width: 768px) {
  .hero__title-main {
    font-size: 2.5rem;
  }

  .hero__title-sub {
    font-size: 1.125rem;
    letter-spacing: 4px;
  }

  .hero__desc {
    font-size: 1rem;
  }

  .hero__stats {
    gap: 24px;
  }

  .hero__stat-num {
    font-size: 1.5rem;
  }

  .hero__actions {
    flex-direction: column;
  }
}
</style>
