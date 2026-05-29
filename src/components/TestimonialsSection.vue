<script setup>
const testimonials = [
  {
    name: '张女士',
    location: '闵行区',
    avatar: '👩',
    rating: 5,
    text: '在小闵到家约了深度保洁，阿姨非常专业，自带工具，厨房擦得锃亮，连油烟机都拆洗了。已经在他们家续费了季度套餐，非常推荐！'
  },
  {
    name: '李先生',
    location: '徐汇区',
    avatar: '👨',
    rating: 5,
    text: '父母年纪大了，给二老约了养老护理服务。护理员很有耐心，陪老人聊天散步，还会量血压测血糖，让我们做子女的非常放心。'
  },
  {
    name: '王女士',
    location: '浦东新区',
    avatar: '👩‍🦰',
    rating: 5,
    text: '朋友推荐的小闵到家，第一次用就感觉很正规。月嫂王姐特别专业，把宝宝照顾得很好，还教了我很多育儿知识。强烈推荐！'
  },
  {
    name: '刘女士',
    location: '静安区',
    avatar: '👩‍🦳',
    rating: 4,
    text: '每周固定约保洁，已经服务了半年多。服务人员很稳定，不用每次重新沟通要求，管家也会定期回访，体验非常好。'
  }
]

const renderStars = (n) => '★'.repeat(n) + '☆'.repeat(5 - n)
</script>

<template>
  <section id="testimonials" class="section testimonials">
    <div class="container">
      <h2 class="section-title">客户评价</h2>
      <p class="section-subtitle">
        来自真实客户的真诚反馈
      </p>

      <div class="testimonials__grid">
        <div v-for="(t, i) in testimonials" :key="i" class="testimonials__card">
          <div class="testimonials__stars">{{ renderStars(t.rating) }}</div>
          <p class="testimonials__text">{{ t.text }}</p>
          <div class="testimonials__author">
            <span class="testimonials__avatar">{{ t.avatar }}</span>
            <div>
              <div class="testimonials__name">{{ t.name }}</div>
              <div class="testimonials__location">{{ t.location }}</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.testimonials {
  background: var(--color-bg);
}

.testimonials__grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 24px;
}

.testimonials__card {
  background: var(--color-bg-section);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  padding: 32px;
  transition: all 0.3s ease;
}

.testimonials__card:hover {
  box-shadow: var(--shadow-md);
  border-color: var(--color-primary-light);
}

.testimonials__stars {
  color: var(--color-primary);
  font-size: 1.125rem;
  letter-spacing: 2px;
  margin-bottom: 16px;
}

.testimonials__text {
  font-size: 0.9375rem;
  line-height: 1.8;
  color: var(--color-text-light);
  margin-bottom: 20px;
}

.testimonials__author {
  display: flex;
  align-items: center;
  gap: 12px;
}

.testimonials__avatar {
  font-size: 2rem;
}

.testimonials__name {
  font-size: 0.9375rem;
  font-weight: 600;
  color: var(--color-text);
}

.testimonials__location {
  font-size: 0.8125rem;
  color: var(--color-text-lighter);
}

@media (max-width: 768px) {
  .testimonials__grid {
    grid-template-columns: 1fr;
  }
}
</style>
