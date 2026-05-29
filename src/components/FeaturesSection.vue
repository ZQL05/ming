<script setup>
import { ref } from 'vue'

const features = [
  {
    icon: '✅',
    title: '严格筛选',
    desc: '所有服务人员均通过背景调查、健康检查、技能考核三重筛选标准。',
    detail: '每一位服务人员入职前都需要通过严格的背景调查（无犯罪记录证明）、全面的健康检查（含传染病筛查）和专业技能的实操考核。通过率仅35%，确保为您推荐的每一位服务人员都是经得起考验的专业人士。',
    stats: '通过率仅 35%',
    numbers: '背景调查 + 健康检查 + 技能考核',
  },
  {
    icon: '📚',
    title: '专业培训',
    desc: '上岗前接受系统化专业培训，持证上岗，定期技能提升。',
    detail: '我们拥有完善的培训体系，所有服务人员需完成至少120课时的岗前培训，涵盖服务礼仪、操作规范、安全知识等内容。上岗后每月进行技能提升培训，每季度进行考核评级，确保服务质量持续提升。',
    stats: '120+ 课时岗前培训',
    numbers: '岗前培训 + 月度提升 + 季度考核',
  },
  {
    icon: '🛡️',
    title: '保险保障',
    desc: '为每位服务人员和客户购买意外险与责任险，全程安心无忧。',
    detail: '我们为每一位在岗服务人员购买了人身意外伤害保险，同时为服务家庭购买了公众责任险。无论是在服务过程中发生意外损坏，还是出现其他意外情况，您都能获得充分的保障，让您用得放心。',
    stats: '双重保险 全程保障',
    numbers: '人身意外险 + 公众责任险',
  },
  {
    icon: '🔄',
    title: '售后服务',
    desc: '不满意可免费重做或退款，专属客服24小时内响应您的反馈。',
    detail: '我们承诺服务质量保障：如果对服务不满意，我们将在24小时内安排免费重做或为您办理退款。每位客户都有专属客服一对一跟进，服务完成后24小时内进行电话回访，确保您的每一条反馈都能得到及时处理。',
    stats: '24小时内响应处理',
    numbers: '免费重做 + 无忧退款 + 专属客服',
  },
  {
    icon: '⭐',
    title: '品质保证',
    desc: '服务过程全程记录，标准化作业流程，确保服务质量始终如一。',
    detail: '我们建立了标准化的服务作业流程，每个服务项目都有详细的操作规范和验收标准。服务人员使用统一的检查清单逐项完成并拍照留底，管理人员定期抽查服务质量，确保每次服务的品质始终如一。',
    stats: '标准化作业 100% 可追溯',
    numbers: '操作规范 + 检查清单 + 质量抽查',
  },
  {
    icon: '💬',
    title: '专属管家',
    desc: '每位客户配备专属服务管家，一对一沟通，贴心定制服务方案。',
    detail: '从第一次咨询开始，我们就会为您配备一位专属服务管家。管家会详细了解您的家庭情况和清洁需求，为您量身定制服务方案。后续服务中，管家会定期与您沟通，根据您的反馈动态调整服务内容，真正做到个性化服务。',
    stats: '一对一管家式服务',
    numbers: '需求评估 + 方案定制 + 动态调整',
  },
]

const selectedFeature = ref(null)

const openDetail = (f) => {
  selectedFeature.value = f
  document.body.style.overflow = 'hidden'
}

const closeDetail = () => {
  selectedFeature.value = null
  document.body.style.overflow = ''
}
</script>

<template>
  <section id="features" class="section features">
    <div class="container">
      <h2 class="section-title">为什么选择我们</h2>
      <p class="section-subtitle">
        六大核心优势，让您享受更安心、更专业的家政服务
      </p>

      <div class="features__grid">
        <div
          v-for="(f, i) in features"
          :key="i"
          class="features__card"
          @click="openDetail(f)"
        >
          <div class="features__icon-wrap">
            <span class="features__icon">{{ f.icon }}</span>
          </div>
          <h3 class="features__title">{{ f.title }}</h3>
          <p class="features__desc">{{ f.desc }}</p>
          <span class="features__link">了解更多 →</span>
        </div>
      </div>
    </div>

    <!-- Feature Detail Modal -->
    <Teleport to="body">
      <Transition name="modal">
        <div v-if="selectedFeature" class="modal__overlay" @click.self="closeDetail">
          <div class="modal__content">
            <button class="modal__close" @click="closeDetail" aria-label="关闭">✕</button>

            <div class="modal__header">
              <div class="modal__header-icon">{{ selectedFeature.icon }}</div>
              <h3 class="modal__title">{{ selectedFeature.title }}</h3>
              <div class="modal__stats">{{ selectedFeature.stats }}</div>
            </div>

            <div class="modal__body">
              <p class="modal__detail">{{ selectedFeature.detail }}</p>

              <div class="modal__numbers">
                <span class="modal__numbers-label">三重保障体系</span>
                <span class="modal__numbers-text">{{ selectedFeature.numbers }}</span>
              </div>
            </div>

            <button class="btn btn-primary modal__cta" @click="closeDetail">
              知道了
            </button>
          </div>
        </div>
      </Transition>
    </Teleport>
  </section>
</template>

<style scoped>
.features {
  background: var(--color-bg);
}

.features__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 28px;
}

.features__card {
  text-align: center;
  padding: 36px 20px;
  border-radius: var(--radius-md);
  transition: all 0.3s ease;
  background: var(--color-bg);
  border: 1px solid var(--color-border);
  cursor: pointer;
}

.features__card:hover {
  border-color: var(--color-primary-light);
  box-shadow: var(--shadow-md);
  transform: translateY(-2px);
}

.features__icon-wrap {
  width: 64px;
  height: 64px;
  margin: 0 auto 20px;
  background: linear-gradient(135deg, #fef3c7, #fde68a);
  border-radius: var(--radius-md);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.3s ease;
}

.features__card:hover .features__icon-wrap {
  transform: scale(1.1);
}

.features__icon {
  font-size: 1.75rem;
}

.features__title {
  font-size: 1.125rem;
  font-weight: 700;
  margin-bottom: 10px;
  color: var(--color-text);
}

.features__desc {
  font-size: 0.9375rem;
  line-height: 1.7;
  color: var(--color-text-light);
  margin-bottom: 12px;
}

.features__link {
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--color-primary-dark);
  opacity: 0;
  transition: opacity 0.3s ease;
}

.features__card:hover .features__link {
  opacity: 1;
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
  max-width: 520px;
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
  text-align: center;
  padding-bottom: 24px;
  border-bottom: 1px solid var(--color-border);
  margin-bottom: 24px;
}

.modal__header-icon {
  font-size: 3rem;
  margin-bottom: 12px;
}

.modal__title {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--color-text);
  margin-bottom: 8px;
}

.modal__stats {
  display: inline-block;
  padding: 4px 16px;
  background: linear-gradient(135deg, #fef3c7, #fde68a);
  color: #92400e;
  font-size: 0.875rem;
  font-weight: 600;
  border-radius: var(--radius-full);
}

.modal__body {
  margin-bottom: 28px;
}

.modal__detail {
  font-size: 0.9375rem;
  line-height: 1.9;
  color: var(--color-text-light);
  margin-bottom: 20px;
}

.modal__numbers {
  display: flex;
  flex-direction: column;
  gap: 6px;
  padding: 16px 20px;
  background: var(--color-bg-alt);
  border-radius: var(--radius-sm);
}

.modal__numbers-label {
  font-size: 0.8125rem;
  font-weight: 600;
  color: #92400e;
}

.modal__numbers-text {
  font-size: 0.9375rem;
  font-weight: 500;
  color: #a16207;
}

.modal__cta {
  width: 100%;
  padding: 14px;
  font-size: 1rem;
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
  .features__grid {
    grid-template-columns: 1fr;
    gap: 20px;
  }

  .features__link {
    opacity: 1;
  }

  .modal__content {
    padding: 24px;
    max-height: 90vh;
  }
}

@media (min-width: 769px) and (max-width: 1024px) {
  .features__grid {
    grid-template-columns: repeat(2, 1fr);
  }
}
</style>
