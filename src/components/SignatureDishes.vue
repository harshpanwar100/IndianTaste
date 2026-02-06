<script setup>
import { ref } from 'vue'

import unnamedImg from '../assets/unnamed.png'
import paneerImg from '../assets/paneer.png'
import rotiImg from '../assets/roti.png'
import momosImg from '../assets/momos.png'

const dishes = ref([
  {
    id: 1,
    name: 'Butter Chicken',
    description: 'Tender chicken in rich, creamy tomato sauce with aromatic spices',
    image: unnamedImg
  },
  {
    id: 2,
    name: 'Biryani',
    description: 'Fragrant basmati rice layered with spiced meat and saffron',
    image: paneerImg
  },
  {
    id: 3,
    name: 'Paneer Tikka',
    description: 'Grilled cottage cheese with bell peppers and tangy marinade',
    image: rotiImg
  },
  {
    id: 4,
    name: 'Samosa',
    description: 'Crispy pastry filled with spiced potatoes and peas',
    image: momosImg
  }
])
</script>

<template>
  <section class="signature-dishes">
    <h2 class="section-title">Our Signature Dishes</h2>
    <div class="dishes-grid">
      <div v-for="dish in dishes" :key="dish.id" class="dish-card">
        <div class="dish-image">
          <img :src="dish.image" :alt="dish.name" />
        </div>
        <div class="dish-info">
          <h3 class="dish-name">{{ dish.name }}</h3>
          <p class="dish-description">{{ dish.description }}</p>
        </div>
      </div>
    </div>
  </section>
  <div class="flex w-full justify-center items-center mt-8 mb-4">
    <button class="bg-black text-white text-xs py-3 px-6 rounded hover:bg-gray-800 transition-colors cursor-pointer"> View Full Menu</button>
    </div>
</template>

<style scoped>
.signature-dishes {
  padding: 5rem 2rem;
  max-width: 1400px;
  margin: 0 auto;
}

.section-title {
  font-family: 'Palatino Linotype', 'Book Antiqua', Palatino, serif;
  font-size: 2.5rem;
  font-weight: 400;
  color: #333;
  text-align: center;
  margin-bottom: 3rem;
  letter-spacing: 4px;
  text-transform: uppercase;
}

.dishes-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 2rem;
}

.dish-card {
  background: #fff;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.1);
  transition: all 0.4s ease;
}

.dish-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.15);
}

.dish-image {
  width: 100%;
  height: 220px;
  overflow: hidden;
}

.dish-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}

.dish-card:hover .dish-image img {
  transform: scale(1.05);
}

.dish-info {
  padding: 1.5rem;
  text-align: center;
}

.dish-name {
  font-family: 'Palatino Linotype', 'Book Antiqua', Palatino, serif;
  font-size: 1.3rem;
  font-weight: 500;
  color: #333;
  margin-bottom: 0.75rem;
  letter-spacing: 1px;
}

.dish-description {
  font-family: 'Arial', sans-serif;
  font-size: 0.9rem;
  color: #666;
  line-height: 1.6;
}

@media (max-width: 1200px) {
  .dishes-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 1.5rem;
  }

  .signature-dishes {
    padding: 4rem 1.5rem;
  }
}

@media (max-width: 768px) {
  .section-title {
    font-size: 2rem;
    margin-bottom: 2rem;
  }

  .dishes-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 1rem;
  }

  .dish-image {
    height: 160px;
  }

  .dish-info {
    padding: 1rem;
  }

  .dish-name {
    font-size: 1.1rem;
  }

  .dish-description {
    font-size: 0.8rem;
  }
}

@media (max-width: 480px) {
  .dishes-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }

  .signature-dishes {
    padding: 3rem 1rem;
  }

  .section-title {
    font-size: 1.6rem;
    letter-spacing: 2px;
  }

  .dish-image {
    height: 200px;
  }
}
</style>
