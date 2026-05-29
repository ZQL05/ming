<script setup>
import { ref } from 'vue'

const form = ref({
  name: '',
  phone: '',
  service: '',
  message: ''
})

const submitted = ref(false)

const handleSubmit = () => {
  submitted.value = true
  setTimeout(() => {
    submitted.value = false
    form.value = { name: '', phone: '', service: '', message: '' }
  }, 3000)
}

const serviceOptions = ['家庭保洁', '月嫂服务', '育儿嫂', '养老护理', '家电清洗', '其他']
</script>

<template>
  <section id="contact" class="section contact">
    <div class="container">
      <h2 class="section-title">预约咨询</h2>
      <p class="section-subtitle">
        留下您的联系方式，我们将尽快为您安排服务
      </p>

      <div class="contact__grid">
        <div class="contact__info">
          <h3 class="contact__info-title">联系我们</h3>

          <div class="contact__info-item">
            <span class="contact__info-icon">📞</span>
            <div>
              <div class="contact__info-label">服务热线</div>
              <div class="contact__info-value">400-888-8888</div>
            </div>
          </div>

          <div class="contact__info-item">
            <span class="contact__info-icon">📱</span>
            <div>
              <div class="contact__info-label">手机</div>
              <div class="contact__info-value">138-0000-8888</div>
            </div>
          </div>

          <div class="contact__info-item">
            <span class="contact__info-icon">📍</span>
            <div>
              <div class="contact__info-label">地址</div>
              <div class="contact__info-value">上海市闵行区漕宝路888号</div>
            </div>
          </div>

          <div class="contact__info-item">
            <span class="contact__info-icon">⏰</span>
            <div>
              <div class="contact__info-label">服务时间</div>
              <div class="contact__info-value">周一至周日 8:00 - 20:00</div>
            </div>
          </div>

          <div class="contact__qr">
            <div class="contact__qr-placeholder">
              <span class="contact__qr-icon">📱</span>
              <span class="contact__qr-text">扫一扫<br>添加客服微信</span>
            </div>
          </div>
        </div>

        <div class="contact__form-wrap">
          <div v-if="submitted" class="contact__success">
            <span class="contact__success-icon">✅</span>
            <h3>提交成功！</h3>
            <p>感谢您的咨询，我们的客服人员将在 30 分钟内与您联系。</p>
          </div>

          <form v-else class="contact__form" @submit.prevent="handleSubmit">
            <div class="contact__field">
              <label class="contact__label">您的姓名</label>
              <input
                v-model="form.name"
                class="contact__input"
                placeholder="请输入您的姓名"
                required
              />
            </div>

            <div class="contact__field">
              <label class="contact__label">手机号码</label>
              <input
                v-model="form.phone"
                class="contact__input"
                placeholder="请输入手机号码"
                type="tel"
                required
              />
            </div>

            <div class="contact__field">
              <label class="contact__label">服务类型</label>
              <select v-model="form.service" class="contact__input" required>
                <option value="" disabled>请选择服务类型</option>
                <option v-for="s in serviceOptions" :key="s" :value="s">{{ s }}</option>
              </select>
            </div>

            <div class="contact__field">
              <label class="contact__label">备注信息</label>
              <textarea
                v-model="form.message"
                class="contact__input contact__textarea"
                placeholder="如有特殊需求请在此说明"
                rows="4"
              ></textarea>
            </div>

            <button type="submit" class="btn btn-primary contact__submit">
              提交预约
            </button>
          </form>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.contact {
  background: var(--color-bg-section);
}

.contact__grid {
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 48px;
  align-items: start;
}

.contact__info-title {
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 32px;
  color: var(--color-text);
}

.contact__info-item {
  display: flex;
  align-items: flex-start;
  gap: 16px;
  margin-bottom: 24px;
}

.contact__info-icon {
  font-size: 1.5rem;
  flex-shrink: 0;
  margin-top: 2px;
}

.contact__info-label {
  font-size: 0.8125rem;
  color: var(--color-text-lighter);
  margin-bottom: 2px;
}

.contact__info-value {
  font-size: 1rem;
  font-weight: 500;
  color: var(--color-text);
}

.contact__qr {
  margin-top: 32px;
}

.contact__qr-placeholder {
  width: 160px;
  height: 160px;
  background: linear-gradient(135deg, #fef3c7, #fde68a);
  border-radius: var(--radius-md);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
}

.contact__qr-icon {
  font-size: 2rem;
}

.contact__qr-text {
  font-size: 0.8125rem;
  color: #92400e;
  text-align: center;
  line-height: 1.4;
}

.contact__form-wrap {
  background: var(--color-white);
  border-radius: var(--radius-lg);
  padding: 40px;
  box-shadow: var(--shadow-md);
}

.contact__form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.contact__field {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.contact__label {
  font-size: 0.875rem;
  font-weight: 600;
  color: var(--color-text);
}

.contact__input {
  padding: 12px 16px;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-sm);
  font-size: 0.9375rem;
  font-family: inherit;
  transition: border-color 0.3s ease;
  background: var(--color-bg-section);
  color: var(--color-text);
}

.contact__input:focus {
  outline: none;
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px rgba(245, 158, 11, 0.15);
}

.contact__textarea {
  resize: vertical;
  min-height: 100px;
}

.contact__submit {
  width: 100%;
  padding: 16px;
  font-size: 1.0625rem;
  margin-top: 8px;
}

/* Success state */
.contact__success {
  text-align: center;
  padding: 60px 20px;
}

.contact__success-icon {
  font-size: 3rem;
  display: block;
  margin-bottom: 16px;
}

.contact__success h3 {
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 12px;
  color: var(--color-text);
}

.contact__success p {
  font-size: 1rem;
  color: var(--color-text-light);
}

@media (max-width: 768px) {
  .contact__grid {
    grid-template-columns: 1fr;
    gap: 32px;
  }

  .contact__form-wrap {
    padding: 24px;
  }
}
</style>
