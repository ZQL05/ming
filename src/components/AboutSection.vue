<script setup>
const values = [
  {
    icon: '🎯',
    title: '我们的使命',
    desc: '让每个家庭都能享受到专业、便捷、安心的家政服务，解放家庭劳动力，提升生活品质。'
  },
  {
    icon: '👁️',
    title: '我们的愿景',
    desc: '成为最受信赖的家政服务品牌，引领行业标准化、专业化发展，让家政服务成为美好生活的标配。'
  },
  {
    icon: '🤝',
    title: '我们的理念',
    desc: '以人为本，诚信经营。用心服务每一个家庭，用专业赢得每一份信任。'
  }
]
</script>

<template>
  <section id="about" class="section about">
    <div class="container">
      <h2 class="section-title">关于小闵到家</h2>
      <p class="section-subtitle">
        一家专注于提供高品质家庭服务的专业机构
      </p>

      <div class="about__intro">
        <div class="about__text">
          <p>
            小闵到家成立于2016年，是一家集家政服务、技能培训、服务管理于一体的综合性家政服务企业。
            我们致力于为客户提供专业、安全、贴心的家庭服务解决方案。
          </p>
          <p>
            公司拥有完善的服务人员培训体系和严格的质量管控标准，
            所有服务人员均经过背景调查、专业培训、实操考核三重筛选，
            确保为客户提供最优质的服务体验。
          </p>
        </div>
        <div class="about__image">
          <div class="about__image-placeholder">
            <span class="about__image-icon">🏠</span>
            <span class="about__image-text">小闵到家 · 让家更温暖</span>
          </div>
        </div>
      </div>

      <div class="about__values">
        <div v-for="(v, i) in values" :key="i" class="about__value-card">
          <span class="about__value-icon">{{ v.icon }}</span>
          <h3 class="about__value-title">{{ v.title }}</h3>
          <p class="about__value-desc">{{ v.desc }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about {
  background: var(--color-bg);
}

.about__intro {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 48px;
  align-items: center;
  margin-bottom: 64px;
}

.about__text p {
  font-size: 1.0625rem;
  line-height: 1.8;
  color: var(--color-text-light);
  margin-bottom: 16px;
}

.about__image-placeholder {
  width: 100%;
  aspect-ratio: 4 / 3;
  background: linear-gradient(135deg, #fef3c7, #fde68a);
  border-radius: var(--radius-lg);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 12px;
}

.about__image-icon {
  font-size: 4rem;
}

.about__image-text {
  font-size: 1.125rem;
  font-weight: 600;
  color: #92400e;
}

.about__values {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.about__value-card {
  text-align: center;
  padding: 40px 24px;
  background: var(--color-bg);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  transition: all 0.3s ease;
}

.about__value-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-lg);
  border-color: var(--color-primary-light);
}

.about__value-icon {
  font-size: 2.5rem;
  display: block;
  margin-bottom: 16px;
}

.about__value-title {
  font-size: 1.25rem;
  font-weight: 700;
  margin-bottom: 12px;
  color: var(--color-text);
}

.about__value-desc {
  font-size: 0.9375rem;
  line-height: 1.7;
  color: var(--color-text-light);
}

@media (max-width: 768px) {
  .about__intro {
    grid-template-columns: 1fr;
    gap: 32px;
  }

  .about__values {
    grid-template-columns: 1fr;
  }
}

@media (min-width: 769px) and (max-width: 1024px) {
  .about__values {
    grid-template-columns: repeat(2, 1fr);
  }
}
</style>
