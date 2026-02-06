<template>
  <section class="dhaba-heritage">
    <div class="container">
      <!-- Left Content Section -->
      <div class="content-section">
        <p class="subtitle">HERITAGE & TRADITION</p>
        <h1 class="title">
          Blending the traditional heart of a roadside dhaba with modern culinary excellence.
        </h1>
        <p class="description">
          Born from a passion for authentic highway dining, The Rustic Dhaba brings the unpretentious joy of Indian comfort food to your table. We celebrate the rustic, the raw, and the real.
        </p>

        <!-- Features Grid -->
        <div class="features">
          <div class="feature-item">
            <div class="icon">🍴</div>
            <h3>Authentic Recipes</h3>
            <p>Generations-old recipes passed down through families.</p>
          </div>

          <div class="feature-item">
            <div class="icon">🌾</div>
            <h3>Farm Fresh</h3>
            <p>Locally sourced organic ingredients for every dish.</p>
          </div>

          <div class="feature-item">
            <div class="icon">🍯</div>
            <h3>Copper Tradition</h3>
            <p>Serving in copper utensils for health and taste.</p>
          </div>
        </div>
      </div>

      <!-- Right Image Grid Section -->
      <div class="image-grid">
        <div class="image-item image-1">
          <img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=600&h=600&fit=crop" alt="Restaurant Interior" />
        </div>
        <div class="image-item image-2">
          <img src="../assets/cook.jpg" alt="Copper Utensils" />
        </div>
        <div class="image-item image-3">
          <img src="https://images.unsplash.com/photo-1574894709920-11b28e7367e3?w=400&h=400&fit=crop" alt="Cooking Fire" />
        </div>
        <div class="image-item image-4">
          <img src="https://images.unsplash.com/photo-1578474846511-04ba529f0b88?w=400&h=500&fit=crop" alt="Dining Area" />
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'DhabaHeritage',
}
</script>

<style scoped>
.dhaba-heritage {
  background: linear-gradient(135deg, #f5f1e8 0%, #e8e4d9 100%);
  padding: 6rem 2rem 8rem;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  width: 100%;
}

.container {
  max-width: 1400px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
}

/* Left Content Section */
.content-section {
  padding: 2rem 0;
}

.subtitle {
  color: #d4752e;
  font-size: 0.875rem;
  font-weight: 600;
  letter-spacing: 2px;
  margin-bottom: 1rem;
}

.title {
  font-size: 2.5rem;
  font-weight: 700;
  color: #2c2c2c;
  line-height: 1.2;
  margin-bottom: 1.5rem;
}

.description {
  color: #666;
  font-size: 1rem;
  line-height: 1.6;
  margin-bottom: 3rem;
}

/* Features */
.features {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
}

.feature-item {
  text-align: left;
}

.icon {
  font-size: 2rem;
  margin-bottom: 1rem;
  color: #d4752e;
}

.feature-item h3 {
  font-size: 1rem;
  font-weight: 600;
  color: #2c2c2c;
  margin-bottom: 0.5rem;
}

.feature-item p {
  font-size: 0.875rem;
  color: #888;
  line-height: 1.4;
}

/* Right Image Grid */
.image-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  grid-template-rows: repeat(2, 1fr);
  gap: 1.5rem;
  height: 600px;
}

.image-item {
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.15);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.image-item:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 40px rgba(0, 0, 0, 0.2);
}

.image-item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.image-1 {
  grid-column: 1 / 2;
  grid-row: 1 / 2;
}

.image-2 {
  grid-column: 2 / 3;
  grid-row: 1 / 2;
}

.image-3 {
  grid-column: 1 / 2;
  grid-row: 2 / 3;
}

.image-4 {
  grid-column: 2 / 3;
  grid-row: 2 / 3;
}

/* Responsive Design */
@media (max-width: 1024px) {
  .container {
    gap: 3rem;
  }

  .title {
    font-size: 2rem;
  }

  .features {
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5rem;
  }

  .image-grid {
    height: 500px;
  }
}

@media (max-width: 768px) {
  .container {
    grid-template-columns: 1fr;
    gap: 3rem;
  }

  .content-section {
    order: 1;
  }

  .image-grid {
    order: 2;
    height: 500px;
  }

  .title {
    font-size: 1.75rem;
  }

  .features {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .feature-item {
    display: flex;
    gap: 1rem;
    align-items: flex-start;
  }

  .icon {
    margin-bottom: 0;
    flex-shrink: 0;
  }
}

@media (max-width: 480px) {
  .dhaba-heritage {
    padding: 1rem;
  }

  .title {
    font-size: 1.5rem;
  }

  .description {
    font-size: 0.9rem;
  }

  .image-grid {
    height: 400px;
    gap: 1rem;
  }

  .image-item {
    border-radius: 15px;
  }

  .feature-item h3 {
    font-size: 0.95rem;
  }

  .feature-item p {
    font-size: 0.8rem;
  }
}
</style>
