<script setup>
import { ref } from 'vue'

const services = [
  {
    icon: '🧹',
    title: '家庭保洁',
    desc: '深度清洁、日常保洁、开荒保洁、擦窗服务，让家一尘不染。',
    tag: '热门',
    detail: '我们提供全方位的家庭保洁服务，采用专业清洁设备和环保清洁剂，为您打造干净整洁的居住环境。所有保洁人员均经过系统培训和实操考核，确保服务质量。',
    features: [
      '全屋表面除尘、地面清洁拖拭',
      '厨房、卫生间深度清洁',
      '门窗玻璃清洁（含窗框、窗槽）',
      '家具、家电表面清洁',
      '角落死角清洁，垃圾清理',
    ],
    process: [
      '预约上门 → 现场评估 → 标准化清洁 → 客户验收',
    ],
    suitable: '适合所有家庭，可按需选择单次或定期服务',
    price: '79元/小时起',
  },
  {
    icon: '👶',
    title: '月嫂服务',
    desc: '专业月嫂，持证上岗，提供科学月子护理和新生儿照顾服务。',
    tag: '金牌',
    detail: '我们的月嫂均持有国家认证的母婴护理资格证书，拥有丰富的实战经验。提供科学坐月子服务，从产妇护理到新生儿照顾，让您和宝宝都能得到专业、细致的照料。',
    features: [
      '产妇月子餐制作、产后恢复指导',
      '新生儿喂养、拍嗝、洗澡、抚触',
      '新生儿黄疸观察、脐带护理',
      '产妇心理疏导、母乳喂养指导',
      '新生儿作息规律培养',
    ],
    process: [
      '需求沟通 → 匹配月嫂 → 视频面试 → 签约上户',
    ],
    suitable: '适合产后需要专业护理的新妈妈和新生儿家庭',
    price: '12800元/26天起',
  },
  {
    icon: '👧',
    title: '育儿嫂',
    desc: '经验丰富的育儿嫂，科学育儿理念，陪伴宝宝健康成长。',
    tag: '',
    detail: '我们的育儿嫂拥有专业的婴幼儿护理知识和丰富的实践经验，用科学的方法陪伴宝宝成长。同时也能分担家庭日常事务，让您安心工作无后顾之忧。',
    features: [
      '婴幼儿日常护理、辅食制作',
      '婴幼儿早教启蒙、绘本阅读',
      '婴幼儿良好习惯培养',
      '简单家务协助、宝宝衣物清洗',
      '宝宝成长记录反馈',
    ],
    process: [
      '需求沟通 → 匹配育儿嫂 → 试用体验 → 长期服务',
    ],
    suitable: '适合有0-3岁宝宝、父母需要工作的家庭',
    price: '5500元/月起',
  },
  {
    icon: '👴',
    title: '养老护理',
    desc: '专业养老护理员，关爱老人生活起居，提供温馨陪伴。',
    tag: '',
    detail: '我们提供专业的居家养老护理服务，护理员均经过专业培训，具备老年人常见病护理知识和应急处理能力。用爱心和耐心陪伴老人，让老人安享晚年。',
    features: [
      '老人生活照料、饮食起居护理',
      '血压、血糖监测及记录',
      '康复按摩、辅助运动',
      '陪诊就医、药品管理',
      '心理陪伴、情感关怀',
    ],
    process: [
      '评估需求 → 匹配护工 → 上门试工 → 正式服务',
    ],
    suitable: '适合家有老人需要日常照料的家庭',
    price: '4500元/月起',
  },
  {
    icon: '🧺',
    title: '衣物洗护',
    desc: '专业衣物洗涤、熨烫、收纳服务，细心呵护每一件衣物。',
    tag: '新增',
    detail: '提供专业级衣物洗护服务，根据不同面料采用对应的洗涤方式。从洗涤、熨烫到收纳一站式完成，让您的衣物得到最专业的呵护。',
    features: [
      '分类洗涤、手洗/机洗选择',
      '专业去渍处理',
      '蒸汽熨烫、挂烫平整',
      '分类折叠、衣柜收纳',
      '换季衣物整理收纳',
    ],
    process: [
      '上门收取 → 分类处理 → 专业洗护 → 送回整理',
    ],
    suitable: '适合工作繁忙、需要专业衣物护理的家庭',
    price: '99元/次起',
  },
  {
    icon: '🔧',
    title: '家电清洗',
    desc: '油烟机、空调、洗衣机等家电深度清洗，保障家庭健康。',
    tag: '',
    detail: '使用专业清洗设备和环保清洗剂，对家电内部进行深度清洁，去除顽固污渍和细菌。定期清洗家电不仅能延长使用寿命，更能保障家人的健康安全。',
    features: [
      '油烟机整机拆洗、油盒清洁',
      '空调蒸发器、过滤网深度清洗',
      '洗衣机内筒、排污口清洁除菌',
      '冰箱除冰、除味、内部清洁',
      '热水器除垢清洗',
    ],
    process: [
      '预约时间 → 上门服务 → 专业清洗 → 测试验收',
    ],
    suitable: '适合需要定期维护家电的所有家庭',
    price: '129元/台起',
  },
]

const selectedService = ref(null)

const openDetail = (service) => {
  selectedService.value = service
  document.body.style.overflow = 'hidden'
}

const closeDetail = () => {
  selectedService.value = null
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
  <section id="services" class="section services">
    <div class="container">
      <h2 class="section-title">服务项目</h2>
      <p class="section-subtitle">
        全方位家庭服务解决方案，满足您的一切需求
      </p>

      <div class="services__grid">
        <div
          v-for="(s, i) in services"
          :key="i"
          class="services__card"
          @click="openDetail(s)"
        >
          <div v-if="s.tag" class="services__tag">{{ s.tag }}</div>
          <span class="services__icon">{{ s.icon }}</span>
          <h3 class="services__title">{{ s.title }}</h3>
          <p class="services__desc">{{ s.desc }}</p>
          <span class="services__link">
            查看详情 →
          </span>
        </div>
      </div>
    </div>

    <!-- Detail Modal -->
    <Teleport to="body">
      <Transition name="modal">
        <div v-if="selectedService" class="modal__overlay" @click.self="closeDetail">
          <div class="modal__content">
            <button class="modal__close" @click="closeDetail" aria-label="关闭">
              ✕
            </button>

            <div class="modal__header">
              <span class="modal__icon">{{ selectedService.icon }}</span>
              <div>
                <h3 class="modal__title">{{ selectedService.title }}</h3>
                <div v-if="selectedService.tag" class="modal__tag">{{ selectedService.tag }}</div>
              </div>
              <span class="modal__price">{{ selectedService.price }}</span>
            </div>

            <div class="modal__body">
              <p class="modal__detail">{{ selectedService.detail }}</p>

              <div class="modal__section">
                <h4 class="modal__section-title">服务内容</h4>
                <ul class="modal__list">
                  <li v-for="(f, j) in selectedService.features" :key="j" class="modal__list-item">
                    <span class="modal__check">✓</span>
                    {{ f }}
                  </li>
                </ul>
              </div>

              <div class="modal__section">
                <h4 class="modal__section-title">服务流程</h4>
                <div class="modal__process">
                  <span v-for="(step, j) in selectedService.process" :key="j" class="modal__step">
                    {{ step }}
                  </span>
                </div>
              </div>

              <div class="modal__suitable">
                <span class="modal__suitable-icon">💡</span>
                {{ selectedService.suitable }}
              </div>
            </div>

            <button class="btn btn-primary modal__cta" @click="goContact">
              立即预约 {{ selectedService.title }}
            </button>
          </div>
        </div>
      </Transition>
    </Teleport>
  </section>
</template>

<style scoped>
.services {
  background: var(--color-bg-section);
}

.services__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.services__card {
  position: relative;
  background: var(--color-white);
  border-radius: var(--radius-md);
  padding: 36px 28px;
  text-align: center;
  border: 1px solid var(--color-border);
  transition: all 0.3s ease;
  overflow: hidden;
  cursor: pointer;
}

.services__card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, var(--color-primary), var(--color-primary-light));
  transform: scaleX(0);
  transition: transform 0.3s ease;
}

.services__card:hover {
  transform: translateY(-6px);
  box-shadow: var(--shadow-xl);
  border-color: transparent;
}

.services__card:hover::before {
  transform: scaleX(1);
}

.services__tag {
  position: absolute;
  top: 12px;
  right: 12px;
  padding: 4px 12px;
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--color-white);
  background: linear-gradient(135deg, var(--color-primary), var(--color-primary-dark));
  border-radius: var(--radius-full);
}

.services__icon {
  font-size: 3rem;
  display: block;
  margin-bottom: 16px;
}

.services__title {
  font-size: 1.25rem;
  font-weight: 700;
  margin-bottom: 12px;
  color: var(--color-text);
}

.services__desc {
  font-size: 0.9375rem;
  line-height: 1.7;
  color: var(--color-text-light);
  margin-bottom: 16px;
}

.services__link {
  font-size: 0.9rem;
  font-weight: 600;
  color: var(--color-primary-dark);
  display: inline-flex;
  align-items: center;
  gap: 4px;
  transition: gap 0.3s ease;
}

.services__card:hover .services__link {
  gap: 8px;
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
  max-width: 600px;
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
}

.modal__close:hover {
  background: var(--color-border);
  color: var(--color-text);
}

.modal__header {
  display: flex;
  align-items: center;
  gap: 16px;
  padding-bottom: 24px;
  border-bottom: 1px solid var(--color-border);
  margin-bottom: 24px;
}

.modal__icon {
  font-size: 3rem;
  flex-shrink: 0;
}

.modal__title {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--color-text);
  margin-bottom: 4px;
}

.modal__tag {
  display: inline-block;
  padding: 2px 10px;
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--color-white);
  background: linear-gradient(135deg, var(--color-primary), var(--color-primary-dark));
  border-radius: var(--radius-full);
}

.modal__price {
  margin-left: auto;
  font-size: 1.125rem;
  font-weight: 700;
  color: var(--color-primary-dark);
  white-space: nowrap;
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
  display: flex;
  align-items: center;
  gap: 8px;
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

.modal__suitable {
  display: flex;
  align-items: flex-start;
  gap: 8px;
  padding: 14px 16px;
  background: var(--color-bg-alt);
  border-radius: var(--radius-sm);
  font-size: 0.875rem;
  color: #92400e;
  line-height: 1.6;
}

.modal__suitable-icon {
  flex-shrink: 0;
}

.modal__cta {
  width: 100%;
  padding: 16px;
  font-size: 1.0625rem;
}

/* Modal transition */
.modal-enter-active {
  transition: all 0.3s ease;
}

.modal-leave-active {
  transition: all 0.2s ease;
}

.modal-enter-from {
  opacity: 0;
}

.modal-enter-from .modal__content {
  transform: scale(0.9) translateY(20px);
}

.modal-leave-to {
  opacity: 0;
}

.modal-leave-to .modal__content {
  transform: scale(0.95);
}

@media (max-width: 768px) {
  .services__grid {
    grid-template-columns: 1fr;
  }

  .modal__content {
    padding: 24px;
    max-height: 90vh;
  }

  .modal__header {
    flex-wrap: wrap;
  }

  .modal__price {
    margin-left: 0;
    width: 100%;
  }
}

@media (min-width: 769px) and (max-width: 1024px) {
  .services__grid {
    grid-template-columns: repeat(2, 1fr);
  }
}
</style>
