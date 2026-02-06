<template>
  <div class="footer-section">
    <!-- Contact Info Bar -->
    <div class="contact-bar">
      <div class="container">
        <div class="contact-grid">
          <!-- Visit Us -->
          <div class="contact-item">
            <div class="icon-wrapper">
              <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor">
                <path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z" stroke-width="0" fill="currentColor"/>
              </svg>
            </div>
            <div class="contact-content">
              <h3>Visit Us</h3>
              <p>123 Spice Route Avenue,</p>
              <p>Chandigarh Junction, Punjab 160001</p>
            </div>
          </div>

          <!-- Get in Touch -->
          <div class="contact-item">
            <div class="icon-wrapper">
              <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor">
                <path d="M20 4H4c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 4l-8 5-8-5V6l8 5 8-5v2z" stroke-width="0" fill="currentColor"/>
              </svg>
            </div>
            <div class="contact-content">
              <h3>Get in Touch</h3>
              <p>+91 987 654 3210</p>
              <p>hello@theIndianTaste.com</p>
            </div>
          </div>

          <!-- Hours -->
          <div class="contact-item">
            <div class="icon-wrapper">
              <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor">
                <circle cx="12" cy="12" r="10" stroke-width="2"/>
                <path d="M12 6v6l4 2" stroke-width="2" stroke-linecap="round"/>
              </svg>
            </div>
            <div class="contact-content">
              <h3>Hours</h3>
              <p>Tue - Sun: 12:00 PM - 11:00 PM</p>
              <p>Closed on Mondays</p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Map Section -->
    <div class="map-section">
      <div id="map" ref="mapContainer" class="map-container"></div>
    </div>

    <!-- Footer -->
    <footer class="footer">
      <div class="container">
        <div class="footer-content">
          <div class="footer-left">
            <div class="footer-logo">
              <svg class="logo-icon" viewBox="0 0 24 24" fill="currentColor">
                <path d="M12 2L2 7v10c0 5.55 3.84 10.74 9 12 5.16-1.26 9-6.45 9-12V7l-10-5z"/>
              </svg>
              <span>Indian Taste</span>
            </div>
          </div>

          <div class="footer-center">
            <a href="#" class="footer-link">Privacy Policy</a>
            <a href="#" class="footer-link">Terms of Service</a>
            <a href="#" class="footer-link">Accessibility</a>
          </div>

          <div class="footer-right">
            <a href="#" class="social-icon" aria-label="Facebook">
              <svg viewBox="0 0 24 24" fill="currentColor">
                <path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/>
              </svg>
            </a>
            <a href="#" class="social-icon" aria-label="Instagram">
              <svg viewBox="0 0 24 24" fill="currentColor">
                <path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/>
              </svg>
            </a>
          </div>
        </div>

        <div class="footer-bottom">
          <p>© 2026 The Indian Taste. All rights reserved. Handcrafted with love.</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<script>
import L from 'leaflet'
import 'leaflet/dist/leaflet.css'

export default {
  name: 'Footer',
  data() {
    return {
      map: null,
      marker: null,
      location: {
        lat: 30.186106,
        lng: 78.174782,
        name: 'Indian Taste',
        address: '123 Spice Route Avenue, Chandigarh Junction, Punjab 160001'
      }
    }
  },
  mounted() {
    this.initMap()
  },
  beforeUnmount() {
    if (this.map) {
      this.map.remove()
    }
  },
  methods: {
    initMap() {
      // Initialize Leaflet map
      this.map = L.map(this.$refs.mapContainer, {
        center: [this.location.lat, this.location.lng],
        zoom: 15,
        zoomControl: true,
        scrollWheelZoom: false
      })

      // Add OpenStreetMap tile layer with custom styling
      L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
        attribution: '© OpenStreetMap contributors',
        className: 'map-tiles'
      }).addTo(this.map)

      // Create custom icon
      const customIcon = L.divIcon({
        className: 'custom-marker',
        html: `
          <div style="
            width: 40px;
            height: 40px;
            background: #d4752e;
            border-radius: 50% 50% 50% 0;
            transform: rotate(-45deg);
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 4px 12px rgba(0,0,0,0.3);
          ">
            <svg style="transform: rotate(45deg); width: 20px; height: 20px; fill: white;" viewBox="0 0 24 24">
              <path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"/>
            </svg>
          </div>
        `,
        iconSize: [40, 40],
        iconAnchor: [20, 40]
      })

      // Add marker
      this.marker = L.marker([this.location.lat, this.location.lng], {
        icon: customIcon
      }).addTo(this.map)

      // Add popup to marker
      this.marker.bindPopup(`
        <div style="text-align: center; padding: 0.5rem;">
          <strong>${this.location.name}</strong><br>
          <small>${this.location.address}</small>
        </div>
      `)
    },
    openInMaps() {
      const url = `https://www.google.com/maps/search/?api=1&query=${this.location.lat},${this.location.lng}`
      window.open(url, '_blank')
    }
  }
}
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.footer-section {
  width: 100%;
}

/* Contact Bar */
.contact-bar {
  background: #f5f1e8;
  padding: 4rem 2rem;
}

.container {
  max-width: 1400px;
  margin: 0 auto;
}

.contact-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 3rem;
}

.contact-item {
  display: flex;
  gap: 1.5rem;
  align-items: flex-start;
}

.icon-wrapper {
  flex-shrink: 0;
  width: 24px;
  height: 24px;
  color: #d4752e;
}

.icon {
  width: 100%;
  height: 100%;
}

.contact-content h3 {
  font-size: 1.125rem;
  font-weight: 600;
  color: #2c2c2c;
  margin-bottom: 0.5rem;
}

.contact-content p {
  font-size: 0.9rem;
  color: #666;
  line-height: 1.6;
  margin: 0.25rem 0;
}

/* Map Section */
.map-section {
  position: relative;
  width: 100%;
  height: 450px;
  background: #e0e0e0;
}

.map-container {
  width: 100%;
  height: 100%;
  filter: grayscale(20%) contrast(90%);
}

/* Custom Leaflet styles */
:deep(.leaflet-tile) {
  filter: hue-rotate(10deg) saturate(0.7);
}

.map-overlay {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  z-index: 1000;
  pointer-events: none;
}

.overlay-card {
  background: white;
  border-radius: 16px;
  padding: 2rem;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
  text-align: center;
  min-width: 280px;
  pointer-events: auto;
}

.location-icon {
  width: 48px;
  height: 48px;
  margin: 0 auto 1rem;
  background: #f0f0f0;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #666;
}

.location-icon svg {
  width: 28px;
  height: 28px;
}

.overlay-card h4 {
  font-size: 1.25rem;
  font-weight: 600;
  color: #2c2c2c;
  margin-bottom: 0.25rem;
}

.overlay-card p {
  font-size: 0.9rem;
  color: #666;
  margin-bottom: 1.5rem;
}

.maps-button {
  background: #666;
  color: white;
  border: none;
  border-radius: 8px;
  padding: 0.75rem 2rem;
  font-size: 0.9rem;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.3s ease;
}

.maps-button:hover {
  background: #4a4a4a;
}

/* Footer */
.footer {
  background: #333;
  color: white;
  padding: 2rem 2rem 1.5rem;
}

.footer-content {
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  align-items: center;
  gap: 2rem;
  padding-bottom: 2rem;
  border-bottom: 1px solid #4a4a4a;
}

.footer-left {
  display: flex;
  align-items: center;
}

.footer-logo {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 1.125rem;
  font-weight: 600;
}

.logo-icon {
  width: 28px;
  height: 28px;
  color: #d4752e;
}

.footer-center {
  display: flex;
  gap: 2rem;
  justify-content: center;
}

.footer-link {
  color: #ccc;
  text-decoration: none;
  font-size: 0.9rem;
  transition: color 0.3s ease;
}

.footer-link:hover {
  color: white;
}

.footer-right {
  display: flex;
  gap: 1rem;
  justify-content: flex-end;
}

.social-icon {
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #4a4a4a;
  border-radius: 50%;
  color: white;
  transition: background 0.3s ease;
}

.social-icon:hover {
  background: #d4752e;
}

.social-icon svg {
  width: 20px;
  height: 20px;
}

.footer-bottom {
  text-align: center;
  padding-top: 1.5rem;
}

.footer-bottom p {
  font-size: 0.85rem;
  color: #999;
}

/* Responsive Design */
@media (max-width: 1024px) {
  .contact-grid {
    gap: 2rem;
  }

  .footer-content {
    grid-template-columns: 1fr;
    gap: 1.5rem;
    text-align: center;
  }

  .footer-center {
    justify-content: center;
  }

  .footer-right {
    justify-content: center;
  }
}

@media (max-width: 768px) {
  .contact-bar {
    padding: 2rem 1.5rem;
  }

  .contact-grid {
    grid-template-columns: 1fr;
    gap: 2.5rem;
  }

  .map-section {
    height: 400px;
  }

  .overlay-card {
    padding: 1.5rem;
    min-width: 260px;
  }

  .footer-content {
    gap: 2rem;
  }

  .footer-center {
    flex-direction: column;
    gap: 1rem;
  }
}

@media (max-width: 480px) {
  .contact-bar {
    padding: 1.5rem 1rem;
  }

  .contact-item {
    gap: 1rem;
  }

  .contact-content h3 {
    font-size: 1rem;
  }

  .contact-content p {
    font-size: 0.85rem;
  }

  .map-section {
    height: 350px;
  }

  .overlay-card {
    padding: 1.25rem;
    min-width: 240px;
  }

  .overlay-card h4 {
    font-size: 1.1rem;
  }

  .maps-button {
    padding: 0.65rem 1.5rem;
    font-size: 0.85rem;
  }

  .footer {
    padding: 1.5rem 1rem;
  }

  .footer-logo {
    font-size: 1rem;
  }

  .logo-icon {
    width: 24px;
    height: 24px;
  }
}
</style>
