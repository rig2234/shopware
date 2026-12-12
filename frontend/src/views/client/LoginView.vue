<template>
  <div class="min-h-screen bg-[#141212] text-[#F4EFEA] grid grid-cols-1 lg:grid-cols-12 selection:bg-[#D99B6A] selection:text-[#141212]">
    
    <!-- Panel Izquierdo: Identidad Editorial (Visible en Desktop) -->
    <aside class="hidden lg:flex lg:col-span-5 xl:col-span-6 relative flex-col justify-between p-12 xl:p-16 bg-[#1A1717] border-r border-[#2B2625] overflow-hidden">
      <!-- Cuadrícula arquitectónica sutil -->
      <div 
        class="absolute inset-0 opacity-[0.04] pointer-events-none"
        style="background-image: linear-gradient(#F4EFEA 1px, transparent 1px), linear-gradient(90deg, #F4EFEA 1px, transparent 1px); background-size: 48px 48px;"
      ></div>

      <!-- Marca superior -->
      <div class="relative z-10 flex items-center justify-between">
        <span class="text-2xl font-extrabold tracking-wider uppercase">
          Shopware<span class="text-[#D99B6A]">©</span>
        </span>
        <span class="text-xs font-mono uppercase tracking-[0.2em] text-[#8E8580]">
          Portal de Acceso
        </span>
      </div>

      <!-- Declaración central -->
      <div class="relative z-10 max-w-md my-auto">
        <div class="w-10 h-[2px] bg-[#D99B6A] mb-8"></div>
        <h2 class="text-4xl xl:text-5xl font-light tracking-tight leading-[1.12] text-[#F4EFEA]">
          Gestión precisa para tu <span class="font-semibold italic text-[#D99B6A]">comercio</span> digital.
        </h2>
        <p class="mt-6 text-sm leading-relaxed text-[#9E958F]">
          Accede a tu espacio de trabajo para administrar inventario, pedidos y métricas en tiempo real sin fricciones.
        </p>
      </div>

      <!-- Pie editorial -->
      <div class="relative z-10 flex items-center justify-between text-xs text-[#736B66] border-t border-[#2B2625] pt-6">
        <span>Conexión cifrada · JWT Auth</span>
        <span>v2.4</span>
      </div>
    </aside>

    <!-- Panel Derecho: Formulario Funcional -->
    <main class="lg:col-span-7 xl:col-span-6 flex flex-col justify-center px-6 py-12 sm:px-12 lg:px-20 xl:px-28 relative">
      
      <!-- Logo móvil -->
      <div class="lg:hidden mb-10">
        <span class="text-2xl font-extrabold tracking-wider uppercase">
          Shopware<span class="text-[#D99B6A]">©</span>
        </span>
      </div>

      <div class="w-full max-w-md mx-auto">
        <!-- Encabezado -->
        <header class="mb-10">
          <p class="text-xs font-mono uppercase tracking-[0.18em] text-[#D99B6A] mb-2">
            Autenticación
          </p>
          <h1 class="text-3xl font-semibold tracking-tight text-[#F4EFEA]">
            Bienvenido de nuevo
          </h1>
          <p class="mt-2 text-sm text-[#9E958F]">
            ¿Aún no tienes cuenta?
            <router-link 
              to="/registro" 
              class="font-medium text-[#F4EFEA] underline decoration-[#D99B6A] decoration-2 underline-offset-4 hover:text-[#D99B6A] transition-colors ml-1"
            >
              Crea una aquí
            </router-link>
          </p>
        </header>

        <!-- Formulario -->
        <form class="space-y-6" @submit.prevent="handleLogin">
          
          <!-- Correo -->
          <div class="group">
            <label for="correo" class="block text-xs font-medium uppercase tracking-wider text-[#B5ACA6] mb-2 group-focus-within:text-[#D99B6A] transition-colors">
              Correo electrónico
            </label>
            <input 
              id="correo"
              v-model="form.correo" 
              type="email" 
              required 
              autocomplete="email"
              placeholder="nombre@empresa.com"
              class="w-full px-4 py-3.5 bg-[#1C1919] border border-[#302B2A] rounded-lg text-[#F4EFEA] placeholder-[#5E5753] text-sm transition-all duration-200 focus:outline-none focus:bg-[#211D1D] focus:border-[#D99B6A] focus:ring-1 focus:ring-[#D99B6A]"
            />
          </div>

          <!-- Contraseña -->
          <div class="group">
            <div class="flex items-center justify-between mb-2">
              <label for="contrasena" class="block text-xs font-medium uppercase tracking-wider text-[#B5ACA6] group-focus-within:text-[#D99B6A] transition-colors">
                Contraseña
              </label>
            </div>
            <div class="relative">
              <input 
                id="contrasena"
                v-model="form.contrasena" 
                :type="verPassword ? 'text' : 'password'" 
                required 
                autocomplete="current-password"
                placeholder="Ingresa tu contraseña"
                class="w-full px-4 py-3.5 pr-11 bg-[#1C1919] border border-[#302B2A] rounded-lg text-[#F4EFEA] placeholder-[#5E5753] text-sm transition-all duration-200 focus:outline-none focus:bg-[#211D1D] focus:border-[#D99B6A] focus:ring-1 focus:ring-[#D99B6A]"
              />
              <button 
                type="button" 
                @click="verPassword = !verPassword"
                :aria-label="verPassword ? 'Ocultar contraseña' : 'Mostrar contraseña'"
                class="absolute inset-y-0 right-0 pr-3.5 flex items-center text-[#736B66] hover:text-[#D99B6A] transition-colors focus:outline-none"
              >
                <i :class="verPassword ? 'pi pi-eye-slash' : 'pi pi-eye'" class="text-sm"></i>
              </button>
            </div>
          </div>

          <!-- Mensaje Feedback con borde lateral de estado -->
          <div 
            v-if="mensaje.texto" 
            role="alert"
            :class="mensaje.error 
              ? 'bg-[#2A1617] text-[#F2A6A6] border-l-4 border-[#E05252]' 
              : 'bg-[#261E18] text-[#E6B894] border-l-4 border-[#D99B6A]'" 
            class="px-4 py-3 rounded-r-lg text-sm font-medium flex items-center gap-3 transition-all"
          >
            <i :class="mensaje.error ? 'pi pi-exclamation-circle text-[#E05252]' : 'pi pi-check-circle text-[#D99B6A]'"></i>
            <span>{{ mensaje.texto }}</span>
          </div>

          <!-- Botón de Inicio de Sesión -->
          <div class="pt-2">
            <button 
              type="submit" 
              :disabled="loading"
              class="w-full py-3.5 px-5 bg-[#D99B6A] hover:bg-[#E2A97B] active:translate-y-[1px] text-[#141212] font-semibold text-sm tracking-wide rounded-lg transition-all duration-150 focus:outline-none focus:ring-2 focus:ring-[#D99B6A] focus:ring-offset-2 focus:ring-offset-[#141212] disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center gap-2 cursor-pointer"
            >
              <i v-if="loading" class="pi pi-spin pi-spinner text-sm"></i>
              <span>{{ loading ? 'Verificando credenciales...' : 'Iniciar sesión' }}</span>
              <i v-if="!loading" class="pi pi-arrow-right text-xs"></i>
            </button>
          </div>

        </form>
      </div>
    </main>

  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

const form = reactive({
  correo: '',
  contrasena: ''
})

const verPassword = ref(false)
const loading = ref(false)
const mensaje = reactive({ texto: '', error: false })

const handleLogin = async () => {
  loading.value = true;
  mensaje.texto = '';
  mensaje.error = false;

  try {
    const response = await fetch('http://localhost:3000/api/auth/login', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        correo: form.correo,
        contrasena: form.contrasena
      })
    });

    const data = await response.json();

    if (!response.ok) {
      throw new Error(data.message || 'Error al iniciar sesión');
    }

    localStorage.setItem('token', data.token);
    localStorage.setItem('usuario', JSON.stringify(data.usuario));

    mensaje.error = false;
    mensaje.texto = '¡Inicio de sesión exitoso!';

    setTimeout(() => {
      const destino = sessionStorage.getItem('redirectAfterLogin')
      sessionStorage.removeItem('redirectAfterLogin')

      if (data.usuario.idRol === 2) {
        router.push('/admin/dashboard')
      } else {
        router.push(destino || '/tienda')
      }
    }, 800)

  } catch (error) {
    mensaje.error = true;
    mensaje.texto = error.message;
  } finally {
    loading.value = false;
  }
};
</script>