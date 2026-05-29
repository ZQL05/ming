<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)
const isMenuOpen = ref(false)

const navItems = [
  { label: '首页', href: '#hero' },
  { label: '关于我们', href: '#about' },
  { label: '服务项目', href: '#services' },
  { label: '优势', href: '#features' },
  { label: '价格', href: '#pricing' },
  { label: '评价', href: '#testimonials' },
  { label: '预约', href: '#contact' },
]

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50
}

const scrollTo = (href) => {
  isMenuOpen.value = false
  const el = document.querySelector(href)
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
  }
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<template>
  <nav class="navbar" :class="{ 'navbar--scrolled': isScrolled }">
    <div class="container navbar__inner">
      <a class="navbar__logo" href="#hero" @click.prevent="scrollTo('#hero')">
        <span class="navbar__logo-icon">🏠</span>
        <span class="navbar__logo-text">小闵到家</span>
      </a>

      <ul class="navbar__links" :class="{ 'navbar__links--open': isMenuOpen }">
        <li v-for="item in navItems" :key="item.href">
          <a
            :href="item.href"
            class="navbar__link"
            @click.prevent="scrollTo(item.href)"
          >
            {{ item.label }}
          </a>
        </li>
      </ul>

      <button class="navbar__toggle" @click="isMenuOpen = !isMenuOpen" aria-label="菜单">
        <span class="navbar__toggle-bar" :class="{ open: isMenuOpen }"></span>
        <span class="navbar__toggle-bar" :class="{ open: isMenuOpen }"></span>
        <span class="navbar__toggle-bar" :class="{ open: isMenuOpen }"></span>
      </button>
    </div>
  </nav>
</template>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  height: var(--nav-height);
  display: flex;
  align-items: center;
  transition: all 0.3s ease;
  background: transparent;
}

.navbar--scrolled {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  box-shadow: var(--shadow-sm);
}

.navbar__inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.navbar__logo {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
}

.navbar__logo-icon {
  font-size: 1.75rem;
}

.navbar__logo-text {
  font-size: 1.5rem;
  font-weight: 700;
  background: linear-gradient(135deg, var(--color-primary), var(--color-primary-dark));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.navbar__links {
  display: flex;
  align-items: center;
  gap: 4px;
}

.navbar__link {
  padding: 8px 16px;
  font-size: 0.95rem;
  font-weight: 500;
  color: var(--color-text);
  border-radius: var(--radius-sm);
  transition: all 0.2s ease;
  position: relative;
}

.navbar__link::after {
  content: '';
  position: absolute;
  bottom: 2px;
  left: 50%;
  transform: translateX(-50%);
  width: 0;
  height: 2px;
  background: var(--color-primary);
  transition: width 0.3s ease;
  border-radius: 1px;
}

.navbar__link:hover {
  color: var(--color-primary-dark);
}

.navbar__link:hover::after {
  width: 60%;
}

.navbar--scrolled .navbar__link {
  color: var(--color-text);
}

.navbar__toggle {
  display: none;
  flex-direction: column;
  gap: 5px;
  padding: 8px;
  background: none;
}

.navbar__toggle-bar {
  display: block;
  width: 24px;
  height: 2px;
  background: var(--color-text);
  border-radius: 2px;
  transition: all 0.3s ease;
}

.navbar__toggle-bar.open:nth-child(1) {
  transform: translateY(7px) rotate(45deg);
}

.navbar__toggle-bar.open:nth-child(2) {
  opacity: 0;
}

.navbar__toggle-bar.open:nth-child(3) {
  transform: translateY(-7px) rotate(-45deg);
}

@media (max-width: 768px) {
  .navbar {
    background: rgba(255, 255, 255, 0.95);
    backdrop-filter: blur(10px);
  }

  .navbar__links {
    position: fixed;
    top: var(--nav-height);
    left: 0;
    right: 0;
    flex-direction: column;
    background: var(--color-white);
    padding: 16px 24px;
    gap: 0;
    box-shadow: var(--shadow-md);
    transform: translateY(-100%);
    opacity: 0;
    pointer-events: none;
    transition: all 0.3s ease;
  }

  .navbar__links--open {
    transform: translateY(0);
    opacity: 1;
    pointer-events: auto;
  }

  .navbar__link {
    display: block;
    padding: 14px 0;
    border-bottom: 1px solid var(--color-border);
  }

  .navbar__link::after {
    display: none;
  }

  .navbar__toggle {
    display: flex;
  }
}
</style>
