<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  isOpen: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['close'])

const closeModal = () => {
  emit('close')
}

const handleKeydown = (e) => {
  if (e.key === 'Escape' && props.isOpen) {
    closeModal()
  }
}

onMounted(() => {
  document.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  document.removeEventListener('keydown', handleKeydown)
})

const menuCategories = ref([
  {
    name: 'Starters',
    items: [
      { name: 'Samosa', description: 'Crispy pastry filled with spiced potatoes and peas', price: '₹80' },
      { name: 'Paneer Pakora', description: 'Fried cottage cheese with gram flour batter', price: '₹150' },
      { name: 'Chicken Tikka', description: 'Marinated chicken pieces grilled in tandoor', price: '₹220' },
      { name: 'Aloo Tikki', description: 'Spiced potato patties served with chutneys', price: '₹100' }
    ]
  },
  {
    name: 'Main Course',
    items: [
      { name: 'Butter Chicken', description: 'Tender chicken in rich, creamy tomato sauce', price: '₹350' },
      { name: 'Biryani', description: 'Fragrant basmati rice with spiced meat and saffron', price: '₹300' },
      { name: 'Paneer Butter Masala', description: 'Cottage cheese in creamy tomato gravy', price: '₹280' },
      { name: 'Dal Makhani', description: 'Black lentils cooked in butter and cream', price: '₹220' }
    ]
  },
  {
    name: 'Breads',
    items: [
      { name: 'Naan', description: 'Soft leavened bread baked in tandoor', price: '₹50' },
      { name: 'Roti', description: 'Whole wheat unleavened bread', price: '₹40' },
      { name: 'Paratha', description: 'Flaky layered bread with ghee', price: '₹70' },
      { name: 'Garlic Naan', description: 'Naan topped with roasted garlic and herbs', price: '₹80' }
    ]
  },
  {
    name: 'Desserts',
    items: [
      { name: 'Gulab Jamun', description: 'Soft milk dumplings in sugar syrup', price: '₹100' },
      { name: 'Rasgulla', description: 'Spongy cottage cheese balls in syrup', price: '₹120' },
      { name: 'Kheer', description: 'Rice pudding with cardamom and nuts', price: '₹90' },
      { name: 'Ice Cream', description: 'Assorted flavors of Indian ice cream', price: '₹150' }
    ]
  }
])
</script>

<template>
  <Transition name="modal">
    <div v-if="isOpen" class="modal-overlay" @click.self="closeModal">
      <div class="modal-container">
        <button class="close-button" @click="closeModal" aria-label="Close menu">
          <svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <line x1="18" y1="6" x2="6" y2="18"></line>
            <line x1="6" y1="6" x2="18" y2="18"></line>
          </svg>
        </button>

        <div class="modal-header">
          <h2 class="modal-title">Our Menu</h2>
          <p class="modal-subtitle">Authentic Indian Cuisine</p>
        </div>

        <div class="modal-content">
          <div v-for="category in menuCategories" :key="category.name" class="menu-category">
            <h3 class="category-title">{{ category.name }}</h3>
            <div class="menu-items">
              <div v-for="item in category.items" :key="item.name" class="menu-item">
                <div class="item-info">
                  <h4 class="item-name">{{ item.name }}</h4>
                  <p class="item-description">{{ item.description }}</p>
                </div>
                <div class="item-price">{{ item.price }}</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </Transition>
</template>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.8);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
  padding: 2rem;
}

.modal-container {
  background: #fff;
  border-radius: 24px;
  max-width: 900px;
  width: 100%;
  max-height: 85vh;
  overflow-y: auto;
  position: relative;
  box-shadow: 0 25px 80px rgba(0, 0, 0, 0.3);
}

.close-button {
  position: absolute;
  top: 1.5rem;
  right: 1.5rem;
  background: #f5f5f5;
  border: none;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  color: #333;
  z-index: 10;
}

.close-button:hover {
  background: #e0e0e0;
  transform: rotate(90deg);
}

.modal-header {
  text-align: center;
  padding: 3rem 2rem 2rem;
  background: linear-gradient(135deg, #c4302b 0%, #8b1e1e 100%);
  border-radius: 24px 24px 0 0;
}

.modal-title {
  font-family: 'Palatino Linotype', 'Book Antiqua', Palatino, serif;
  font-size: 3rem;
  font-weight: 400;
  color: #fff;
  letter-spacing: 4px;
  text-transform: uppercase;
  margin-bottom: 0.5rem;
}

.modal-subtitle {
  font-family: 'Palatino Linotype', 'Book Antiqua', Palatino, serif;
  font-size: 1.1rem;
  color: rgba(255, 255, 255, 0.8);
  letter-spacing: 2px;
}

.modal-content {
  padding: 2.5rem;
}

.menu-category {
  margin-bottom: 2.5rem;
}

.menu-category:last-child {
  margin-bottom: 0;
}

.category-title {
  font-family: 'Palatino Linotype', 'Book Antiqua', Palatino, serif;
  font-size: 1.5rem;
  font-weight: 500;
  color: #c4302b;
  margin-bottom: 1.25rem;
  padding-bottom: 0.75rem;
  border-bottom: 2px solid #f0f0f0;
  letter-spacing: 2px;
  text-transform: uppercase;
}

.menu-items {
  display: grid;
  gap: 1rem;
}

.menu-item {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 1rem;
  padding: 1rem;
  border-radius: 12px;
  background: #fafafa;
  transition: all 0.3s ease;
}

.menu-item:hover {
  background: #f5f5f5;
  transform: translateX(5px);
}

.item-info {
  flex: 1;
}

.item-name {
  font-family: 'Palatino Linotype', 'Book Antiqua', Palatino, serif;
  font-size: 1.1rem;
  font-weight: 500;
  color: #333;
  margin-bottom: 0.35rem;
}

.item-description {
  font-size: 0.9rem;
  color: #777;
  line-height: 1.5;
}

.item-price {
  font-family: 'Palatino Linotype', 'Book Antiqua', Palatino, serif;
  font-size: 1.1rem;
  font-weight: 500;
  color: #c4302b;
  white-space: nowrap;
}

.modal-container::-webkit-scrollbar {
  width: 8px;
}

.modal-container::-webkit-scrollbar-track {
  background: #f1f1f1;
  border-radius: 4px;
}

.modal-container::-webkit-scrollbar-thumb {
  background: #ccc;
  border-radius: 4px;
}

.modal-container::-webkit-scrollbar-thumb:hover {
  background: #aaa;
}

.modal-enter-active,
.modal-leave-active {
  transition: all 0.4s ease;
}

.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}

.modal-enter-from .modal-container,
.modal-leave-to .modal-container {
  transform: scale(0.9) translateY(20px);
}

@media (max-width: 768px) {
  .modal-overlay {
    padding: 1rem;
    align-items: flex-end;
  }

  .modal-container {
    max-height: 90vh;
    border-radius: 24px 24px 0 0;
  }

  .modal-header {
    padding: 2rem 1.5rem 1.5rem;
    border-radius: 24px 24px 0 0;
  }

  .modal-title {
    font-size: 2rem;
  }

  .modal-content {
    padding: 1.5rem;
  }

  .close-button {
    top: 1rem;
    right: 1rem;
    width: 40px;
    height: 40px;
  }

  .menu-item {
    flex-direction: column;
    gap: 0.5rem;
  }

  .item-price {
    align-self: flex-start;
  }
}
</style>
