<script setup>
import { computed, ref } from 'vue'

const nombre = ref('Elisa')
const editando = ref(false)
const nuevoNombre = ref('Elisa')

const saludo = computed(() => {
  const hora = new Date().getHours()
  if (hora < 12) return '¡Buenos días'
  if (hora < 19) return '¡Buenas tardes'
  return '¡Buenas noches'
})

const tecnologias = [
  {
    titulo: 'Vue 3',
    badge: 'Frontend',
    badgeClass: 'text-bg-success',
    descripcion:
      'Framework progresivo de JavaScript para construir interfaces reactivas y modulares.',
  },
  {
    titulo: 'Vite',
    badge: 'Bundler',
    badgeClass: 'text-bg-warning',
    descripcion:
      'Entorno de desarrollo ultrarrápido con recarga instantánea de módulos (HMR).',
  },
  {
    titulo: 'Bootstrap 5',
    badge: 'Diseño CSS',
    badgeClass: 'text-bg-primary',
    descripcion:
      'Sistema de rejilla adaptable y componentes listos para un diseño limpio y responsivo.',
  },
]

function guardarNombre() {
  const limpio = nuevoNombre.value.trim()
  if (limpio) {
    nombre.value = limpio
  }
  editando.value = false
}

function cancelarEdicion() {
  nuevoNombre.value = nombre.value
  editando.value = false
}
</script>

<template>
  <div class="d-flex flex-column min-vh-100">
    <!-- Barra de navegación -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark shadow-sm">
      <div class="container">
        <a class="navbar-brand fw-semibold" href="#">Ejemplo 1</a>
        <span class="badge rounded-pill text-bg-light text-dark">
          Vue + Vite + Bootstrap
        </span>
      </div>
    </nav>

    <!-- Sección principal de bienvenida -->
    <header class="hero-section text-white py-5 shadow-sm">
      <div class="container py-4 text-center">
        <span class="badge bg-white text-primary fw-semibold px-3 py-2 mb-3 rounded-pill">
          Página de Bienvenida
        </span>

        <h1 class="display-4 fw-bold mb-3">
          {{ saludo }}, {{ nombre }}!
        </h1>

        <p class="lead mx-auto mb-4" style="max-width: 640px;">
          Bienvenida a tu nueva aplicación web creada con <strong>Vue</strong>,
          <strong>Vite</strong> y diseñada con <strong>Bootstrap</strong>.
        </p>

        <div v-if="!editando" class="d-flex justify-content-center gap-2 flex-wrap">
          <button
            type="button"
            class="btn btn-light btn-lg fw-semibold text-primary px-4"
            @click="editando = true"
          >
            Personalizar nombre
          </button>
        </div>

        <form
          v-else
          class="row g-2 justify-content-center align-items-center mt-2"
          @submit.prevent="guardarNombre"
        >
          <div class="col-auto">
            <input
              v-model="nuevoNombre"
              type="text"
              class="form-control form-control-lg"
              placeholder="Escribe tu nombre"
              aria-label="Nombre de bienvenida"
            />
          </div>
          <div class="col-auto d-flex gap-2">
            <button type="submit" class="btn btn-light btn-lg fw-semibold text-primary">
              Guardar
            </button>
            <button
              type="button"
              class="btn btn-outline-light btn-lg"
              @click="cancelarEdicion"
            >
              Cancelar
            </button>
          </div>
        </form>
      </div>
    </header>

    <!-- Tarjetas de tecnologías -->
    <main class="container my-5 flex-grow-1">
      <div class="text-center mb-4">
        <h2 class="h3 fw-bold">Base del proyecto</h2>
        <p class="text-muted mb-0">
          Todo listo para comenzar a desarrollar dentro de la carpeta <code>ejemplo 1</code>.
        </p>
      </div>

      <div class="row g-4">
        <div
          v-for="tech in tecnologias"
          :key="tech.titulo"
          class="col-md-4"
        >
          <div class="card h-100 border-0 shadow-sm feature-card">
            <div class="card-body p-4">
              <div class="d-flex justify-content-between align-items-center mb-3">
                <h3 class="h5 card-title fw-bold mb-0">{{ tech.titulo }}</h3>
                <span class="badge" :class="tech.badgeClass">{{ tech.badge }}</span>
              </div>
              <p class="card-text text-secondary mb-0">
                {{ tech.descripcion }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </main>

    <!-- Pie de página -->
    <footer class="bg-white border-top py-3 mt-auto">
      <div class="container text-center text-muted small">
        Aplicación de bienvenida para <strong>{{ nombre }}</strong> &middot; Vue + Vite + Bootstrap
      </div>
    </footer>
  </div>
</template>
