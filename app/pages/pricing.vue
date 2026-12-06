<script setup lang="ts">
const plans = [
  {
    name: 'Starter',
    price: 'Rp1.5jt',
    features: ['Brand audit', 'Landing page satu halaman', 'Desain visual dasar'],
    highlight: false,
  },
  {
    name: 'Growth',
    price: 'Rp3.5jt',
    features: ['Brand identity lengkap', 'Landing page premium', 'Copywriting ringan'],
    highlight: true,
  },
  {
    name: 'Scale',
    price: 'Rp6jt',
    features: ['Strategy marketing', 'Campaign creative', 'Support konsultasi rutin'],
    highlight: false,
  },
]
</script>

<template>


    <section class="hero-card">
      <p class="eyebrow">Pricing</p>
      <h1>Pilih paket yang paling sesuai dengan kebutuhan brand Anda.</h1>

      <div class="pricing-grid">
        <article v-for="plan in plans" :key="plan.name" :class="['plan-card', { highlight: plan.highlight }]">
          <p class="plan-name">{{ plan.name }}</p>
          <h2>{{ plan.price }}</h2>
          <ul>
            <li v-for="feature in plan.features" :key="feature">{{ feature }}</li>
          </ul>
          <NuxtLink to="/contact" class="btn">Pilih paket</NuxtLink>
        </article>
      </div>
    </section>
</template>

<style scoped>
:global(body) {
  margin: 0;
  font-family: 'Inter', 'Segoe UI', sans-serif;
  background: #f3faf5;
  color: #123127;
}

* {
  box-sizing: border-box;
}

.nav a {
  color: #214f41;
  text-decoration: none;
  font-weight: 600;
}

.hero-card {
  background: linear-gradient(135deg, #ebfff5, #dff7ed);
  border: 1px solid rgba(20, 96, 72, 0.08);
  border-radius: 32px;
  padding: 48px 32px;
  box-shadow: 0 24px 80px rgba(18, 83, 62, 0.06);
}

.eyebrow {
  margin: 0 0 18px;
  font-size: 0.79rem;
  font-weight: 800;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: #1a9b73;
}

.hero-card h1 {
  margin: 0;
  font-size: clamp(2.2rem, 4vw, 3.5rem);
  line-height: 1.08;
  letter-spacing: -0.05em;
}

.pricing-grid {
  margin-top: 28px;
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 20px;
}

.plan-card {
  padding: 26px 20px;
  border-radius: 24px;
  background: rgba(255, 255, 255, 0.7);
  border: 1px solid rgba(130, 74, 67, 0.08);
}

.plan-card.highlight {
  background: linear-gradient(135deg, #ecfff4, #d8f9e9);
  border-color: rgba(14, 125, 86, 0.22);
  transform: translateY(-4px);
}

.plan-name {
  margin: 0 0 12px;
  color: #6d514d;
  font-weight: 700;
}

.plan-card h2 {
  margin: 0 0 16px;
  font-size: 2rem;
  letter-spacing: -0.04em;
}

.plan-card ul {
  margin: 0 0 20px;
  padding-left: 18px;
  color: #4f3d3b;
  line-height: 2;
}

.btn {
  display: inline-flex;
  justify-content: center;
  align-items: center;
  padding: 12px 22px;
  border-radius: 999px;
  background: linear-gradient(135deg, #18b57d, #0f8b63);
  color: white;
  text-decoration: none;
  font-weight: 700;
  flex-shrink: 0;
}

.plan-card .btn {
  width: 100%;
  padding: 14px 20px;
}

@media (max-width: 640px) {
  .topbar {
    display: grid;
    justify-content: center;
    text-align: center;
  }

  .nav {
    justify-content: center;
  }

  .pricing-grid {
    grid-template-columns: 1fr;
  }
}
</style>