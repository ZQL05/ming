<script setup>
import { ref } from 'vue'

const plans = [
  {
    name: '日常保洁',
    price: '79',
    unit: '元/小时',
    desc: '适合日常家庭清洁维护',
    features: [
      '全屋表面除尘',
      '地面清洁拖拭',
      '厨房台面清洁',
      '卫生间清洁',
      '垃圾清理',
    ],
    popular: false,
    detail: '日常保洁服务适合每周或每两周一次的定期清洁维护，帮助您保持家庭环境的日常整洁。服务人员会按照标准化流程对全屋进行系统清洁，让您随时享受干净舒适的居住环境。',
    suitable: '适合上班族、忙碌家庭、老人，需要定期保持居家整洁的客户',
    process: '预约上门 → 全屋清洁 → 重点区域处理 → 客户验收',
    includes: '基础清洁工具和环保清洁剂由服务人员自带',
  },
  {
    name: '深度保洁',
    price: '299',
    unit: '元/次',
    desc: '适合定期深度清洁需求',
    features: [
      '日常保洁全部项目',
      '家电表面深度清洁',
      '门窗玻璃清洁',
      '橱柜内部清洁',
      '角落死角清洁',
      '消毒除菌处理',
    ],
    popular: true,
    detail: '深度保洁在日常保洁基础上，对家居环境进行更全面、更深入的清洁。重点处理日常容易忽略的卫生死角、家电表面、橱柜内部等区域，配合专业消毒除菌，为您打造真正洁净的居住环境。',
    suitable: '适合有老人、小孩、宠物的家庭，或换季时需要彻底清洁的客户',
    process: '预约上门 → 全面除尘 → 深度清洁 → 消毒除菌 → 客户验收',
    includes: '含专业清洁设备、环保清洁剂、消毒用品',
  },
  {
    name: '全屋大扫除',
    price: '599',
    unit: '元/次',
    desc: '适合换季或搬家清洁',
    features: [
      '深度保洁全部项目',
      '全套家电深度清洗',
      '全屋收纳整理',
      '窗帘沙发清洗',
      '地毯深度清洁',
      '全屋消毒杀菌',
    ],
    popular: false,
    detail: '全屋大扫除是我们的旗舰服务，一次彻底的大扫除让您的家焕然一新。服务涵盖全屋所有区域的深度清洁、家电清洗、收纳整理和消毒杀菌，适合在换季、节前或搬家后进行一次彻底的清洁。',
    suitable: '适合换季大扫除、春节前扫除、搬家前后、退租清洁等场景',
    process: '预约评估 → 全屋深度清洁 → 家电专业清洗 → 收纳整理 → 消毒杀菌 → 客户验收',
    includes: '含全套专业设备、环保清洁剂、消毒用品，无需客户准备任何工具',
  },
]

const selectedPlan = ref(null)

const openDetail = (plan) => {
  selectedPlan.value = plan
  document.body.style.overflow = 'hidden'
}

const closeDetail = () => {
  selectedPlan.value = null
  document.body.style.overflow = ''
}

const goContact = () => {
  closeDetail()
  setTimeout(() => {
    document.querySelector('#contact')?.scrollIntoView({ behavior: 'smooth' })
  }, 100)
}
</script>

<template>
  <section id="pricing" class="section pricing">
    <div class="container">
      <h2 class="section-title">服务价格</h2>
      <p class="section-subtitle">
        透明定价，无隐形消费，让每一分钱都花得明白
      </p>

      <div class="pricing__grid">
        <div
          v-for="(plan, i) in plans"
          :key="i"
          class="pricing__card"
          :class="{ 'pricing__card--popular': plan.popular }"
          @click="openDetail(plan)"
        >
          <div v-if="plan.popular" class="pricing__badge">最受欢迎</div>
          <h3 class="pricing__name">{{ plan.name }}</h3>
          <div class="pricing__price">
            <span class="pricing__currency">¥</span>
            <span class="pricing__amount">{{ plan.price }}</span>
            <span class="pricing__unit">{{ plan.unit }}</span>
          </div>
          <p class="pricing__desc">{{ plan.desc }}</p>
          <ul class="pricing__features">
            <li v-for="(f, j) in plan.features" :key="j" class="pricing__feature">
              <span class="pricing__check">✓</span>
              {{ f }}
            </li>
          </ul>
          <span class="btn" :class="plan.popular ? 'btn-primary' : 'btn-outline'" @click.stop="openDetail(plan)">
            查看详情
          </span>
        </div>
      </div>
    </div>

    <!-- Pricing Detail Modal -->
    <Teleport to="body">
      <Transition name="modal">
        <div v-if="selectedPlan" class="modal__overlay" @click.self="closeDetail">
          <div class="modal__content">
            <button class="modal__close" @click="closeDetail" aria-label="关闭">✕</button>

            <div class="modal__header">
              <div class="modal__header-info">
                <div class="modal__header-top">
                  <h3 class="modal__title">{{ selectedPlan.name }}</h3>
                  <div v-if="selectedPlan.popular" class="modal__tag">最受欢迎</div>
                </div>
                <div class="modal__price">
                  <span class="modal__currency">¥</span>
                  <span class="modal__amount">{{ selectedPlan.price }}</span>
                  <span class="modal__unit">{{ selectedPlan.unit }}</span>
                </div>
              </div>
            </div>

            <div class="modal__body">
              <p class="modal__detail">{{ selectedPlan.detail }}</p>

              <div class="modal__section">
                <h4 class="modal__section-title">服务内容</h4>
                <ul class="modal__list">
                  <li v-for="(f, j) in selectedPlan.features" :key="j" class="modal__list-item">
                    <span class="modal__check">✓</span>
                    {{ f }}
                  </li>
                </ul>
              </div>

              <div class="modal__section">
                <h4 class="modal__section-title">服务流程</h4>
                <div class="modal__process">
                  <span class="modal__step">{{ selectedPlan.process }}</span>
                </div>
              </div>

              <div class="modal__info-card">
                <div class="modal__info-row">
                  <span class="modal__info-label">🎯 适合人群</span>
                  <span class="modal__info-text">{{ selectedPlan.suitable }}</span>
                </div>
                <div class="modal__info-row">
                  <span class="modal__info-label">📦 包含用具</span>
                  <span class="modal__info-text">{{ selectedPlan.includes }}</span>
                </div>
              </div>
            </div>

            <button class="btn btn-primary modal__cta" @click="goContact">
              立即预约 · {{ selectedPlan.name }}
            </button>
          </div>
        </div>
      </Transition>
    </Teleport>
  </section>
</template>

<style scoped>
.pricing {
  background: var(--color-bg-section);
}

.pricing__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
  align-items: start;
}

.pricing__card {
  position: relative;
  background: var(--color-white);
  border-radius: var(--radius-lg);
  padding: 40px 28px;
  border: 1px solid var(--color-border);
  transition: all 0.3s ease;
  display: flex;
  flex-direction: column;
  cursor: pointer;
}

.pricing__card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-lg);
}

.pricing__card--popular {
  border-color: var(--color-primary);
  box-shadow: 0 0 0 2px var(--color-primary-light), var(--shadow-lg);
  transform: scale(1.03);
}

.pricing__card--popular:hover {
  transform: scale(1.03) translateY(-4px);
}

.pricing__badge {
  position: absolute;
  top: -12px;
  left: 50%;
  transform: translateX(-50%);
  padding: 6px 20px;
  background: linear-gradient(135deg, var(--color-primary), var(--color-primary-dark));
  color: var(--color-white);
  font-size: 0.8125rem;
  font-weight: 600;
  border-radius: var(--radius-full);
  white-space: nowrap;
}

.pricing__name {
  font-size: 1.25rem;
  font-weight: 600;
  color: var(--color-text);
  margin-bottom: 16px;
}

.pricing__price {
  margin-bottom: 12px;
  display: flex;
  align-items: baseline;
  gap: 2px;
}

.pricing__currency {
  font-size: 1.25rem;
  font-weight: 600;
  color: var(--color-primary-dark);
}

.pricing__amount {
  font-size: 3rem;
  font-weight: 800;
  color: var(--color-primary-dark);
  line-height: 1;
}

.pricing__unit {
  font-size: 0.9375rem;
  color: var(--color-text-light);
}

.pricing__desc {
  font-size: 0.875rem;
  color: var(--color-text-lighter);
  margin-bottom: 24px;
  padding-bottom: 24px;
  border-bottom: 1px solid var(--color-border);
}

.pricing__features {
  display: flex;
  flex-direction: column;
  gap: 14px;
  margin-bottom: 32px;
  flex: 1;
}

.pricing__feature {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 0.9375rem;
  color: var(--color-text-light);
}

.pricing__check {
  color: var(--color-primary);
  font-weight: 700;
  font-size: 1rem;
  flex-shrink: 0;
}

/* === Modal Styles === */
.modal__overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  backdrop-filter: blur(4px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
  padding: 24px;
}

.modal__content {
  background: var(--color-white);
  border-radius: var(--radius-lg);
  max-width: 560px;
  width: 100%;
  max-height: 85vh;
  overflow-y: auto;
  padding: 40px;
  position: relative;
  box-shadow: var(--shadow-xl);
}

.modal__close {
  position: absolute;
  top: 16px;
  right: 16px;
  width: 36px;
  height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--color-bg-section);
  border-radius: 50%;
  font-size: 1rem;
  color: var(--color-text-light);
  transition: all 0.2s ease;
  border: none;
  cursor: pointer;
}

.modal__close:hover {
  background: var(--color-border);
  color: var(--color-text);
}

.modal__header {
  padding-bottom: 24px;
  border-bottom: 1px solid var(--color-border);
  margin-bottom: 24px;
}

.modal__header-top {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 12px;
}

.modal__title {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--color-text);
}

.modal__tag {
  display: inline-block;
  padding: 3px 12px;
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--color-white);
  background: linear-gradient(135deg, var(--color-primary), var(--color-primary-dark));
  border-radius: var(--radius-full);
}

.modal__price {
  display: flex;
  align-items: baseline;
  gap: 2px;
}

.modal__currency {
  font-size: 1.25rem;
  font-weight: 600;
  color: var(--color-primary-dark);
}

.modal__amount {
  font-size: 2.5rem;
  font-weight: 800;
  color: var(--color-primary-dark);
  line-height: 1;
}

.modal__unit {
  font-size: 1rem;
  color: var(--color-text-light);
}

.modal__body {
  margin-bottom: 28px;
}

.modal__detail {
  font-size: 0.9375rem;
  line-height: 1.8;
  color: var(--color-text-light);
  margin-bottom: 24px;
}

.modal__section {
  margin-bottom: 20px;
}

.modal__section-title {
  font-size: 1rem;
  font-weight: 700;
  color: var(--color-text);
  margin-bottom: 12px;
}

.modal__list {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.modal__list-item {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  font-size: 0.9375rem;
  color: var(--color-text-light);
  line-height: 1.6;
}

.modal__check {
  color: var(--color-primary);
  font-weight: 700;
  flex-shrink: 0;
  margin-top: 2px;
}

.modal__process {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.modal__step {
  display: inline-flex;
  padding: 8px 16px;
  background: linear-gradient(135deg, #fef3c7, #fde68a);
  color: #92400e;
  font-size: 0.875rem;
  font-weight: 500;
  border-radius: var(--radius-full);
}

.modal__info-card {
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 16px;
  background: var(--color-bg-alt);
  border-radius: var(--radius-sm);
}

.modal__info-row {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.modal__info-label {
  font-size: 0.8125rem;
  font-weight: 600;
  color: #92400e;
}

.modal__info-text {
  font-size: 0.875rem;
  color: #a16207;
  line-height: 1.5;
}

.modal__cta {
  width: 100%;
  padding: 16px;
  font-size: 1.0625rem;
}

/* Transition */
.modal-enter-active {
  transition: all 0.3s ease;
}

.modal-leave-active {
  transition: all 0.2s ease;
}

.modal-enter-from {
  opacity: 0;
}

.modal-leave-to {
  opacity: 0;
}

@media (max-width: 768px) {
  .pricing__grid {
    grid-template-columns: 1fr;
  }

  .pricing__card--popular {
    transform: none;
  }

  .pricing__card--popular:hover {
    transform: translateY(-4px);
  }

  .modal__content {
    padding: 24px;
    max-height: 90vh;
  }
}

@media (min-width: 769px) and (max-width: 1024px) {
  .pricing__grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .pricing__card:last-child {
    grid-column: 1 / -1;
    max-width: 50%;
    margin: 0 auto;
  }
}
</style>
