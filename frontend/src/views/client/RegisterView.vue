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
          Registro de Cuenta
        </span>
      </div>

      <!-- Declaración central -->
      <div class="relative z-10 max-w-md my-auto">
        <div class="w-10 h-[2px] bg-[#D99B6A] mb-8"></div>
        <h2 class="text-4xl xl:text-5xl font-light tracking-tight leading-[1.12] text-[#F4EFEA]">
          Construye tu espacio en el <span class="font-semibold italic text-[#D99B6A]">comercio</span> moderno.
        </h2>
        <p class="mt-6 text-sm leading-relaxed text-[#9E958F]">
          Crea tu cuenta en segundos. Verificamos tu correo electrónico para garantizar la seguridad de tus pedidos y credenciales.
        </p>

        <!-- Indicador editorial de flujo -->
        <div class="mt-10 pt-6 border-t border-[#2B2625] grid grid-cols-2 gap-4 text-xs">
          <div>
            <span class="font-mono text-[#D99B6A] block mb-1">01 · CREDENCIALES</span>
            <span class="text-[#8E8580]">Configura tu perfil de acceso</span>
          </div>
          <div>
            <span class="font-mono text-[#D99B6A] block mb-1">02 · VERIFICACIÓN</span>
            <span class="text-[#8E8580]">Confirmación por código OTP</span>
          </div>
        </div>
      </div>

      <!-- Pie editorial -->
      <div class="relative z-10 flex items-center justify-between text-xs text-[#736B66] border-t border-[#2B2625] pt-6">
        <span>Verificación en dos pasos · OTP</span>
        <span>v2.4</span>
      </div>
    </aside>

    <!-- Panel Derecho: Formulario Funcional -->
    <main class="lg:col-span-7 xl:col-span-6 flex flex-col justify-center px-6 py-12 sm:px-12 lg:px-20 xl:px-28 relative">
      
      <!-- Logo móvil -->
      <div class="lg:hidden mb-10 flex items-center justify-between">
        <span class="text-2xl font-extrabold tracking-wider uppercase">
          Shopware<span class="text-[#D99B6A]">©</span>
        </span>
        <span class="text-xs font-mono uppercase tracking-widest text-[#8E8580]">
          Paso 0{{ paso }} / 02
        </span>
      </div>

      <div class="w-full max-w-md mx-auto">
        <!-- Encabezado dinámico según el paso -->
        <header class="mb-10">
          <div class="flex items-center justify-between mb-2">
            <p class="text-xs font-mono uppercase tracking-[0.18em] text-[#D99B6A]">
              {{ paso === 1 ? 'Paso 01 · Datos de cuenta' : 'Paso 02 · Seguridad' }}
            </p>
            <!-- Barra de progreso minimalista -->
            <div class="flex items-center gap-1.5" aria-hidden="true">
              <span class="h-1 w-6 rounded-full bg-[#D99B6A] transition-all duration-300"></span>
              <span 
                :class="paso === 2 ? 'bg-[#D99B6A]' : 'bg-[#302B2A]'" 
                class="h-1 w-6 rounded-full transition-all duration-300"
              ></span>
            </div>
          </div>

          <h1 class="text-3xl font-semibold tracking-tight text-[#F4EFEA]">
            {{ paso === 1 ? 'Crea tu cuenta' : 'Verifica tu correo' }}
          </h1>

          <p v-if="paso === 1" class="mt-2 text-sm text-[#9E958F]">
            ¿Ya tienes una cuenta?
            <router-link 
              to="/login" 
              class="font-medium text-[#F4EFEA] underline decoration-[#D99B6A] decoration-2 underline-offset-4 hover:text-[#D99B6A] transition-colors ml-1"
            >
              Inicia sesión aquí
            </router-link>
          </p>
          <p v-else class="mt-2 text-sm text-[#9E958F]">
            Enviamos un código de 6 dígitos a 
            <span class="text-[#F4EFEA] font-medium">{{ form.correo }}</span>
          </p>
        </header>

        <!-- PASO 1: Ingreso de datos iniciales -->
        <form v-if="paso === 1" class="space-y-5" @submit.prevent="handleSolicitarCodigo">
          
          <!-- Nombre de usuario -->
          <div class="group">
            <label for="nombre" class="block text-xs font-medium uppercase tracking-wider text-[#B5ACA6] mb-2 group-focus-within:text-[#D99B6A] transition-colors">
              Nombre de usuario
            </label>
            <input 
              id="nombre"
              v-model="form.nombre" 
              type="text" 
              required 
              autocomplete="username"
              placeholder="Ej. rigoberto"
              class="w-full px-4 py-3.5 bg-[#1C1919] border border-[#302B2A] rounded-lg text-[#F4EFEA] placeholder-[#5E5753] text-sm transition-all duration-200 focus:outline-none focus:bg-[#211D1D] focus:border-[#D99B6A] focus:ring-1 focus:ring-[#D99B6A]"
            />
          </div>

          <!-- Correo electrónico -->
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
            <label for="contrasena" class="block text-xs font-medium uppercase tracking-wider text-[#B5ACA6] mb-2 group-focus-within:text-[#D99B6A] transition-colors">
              Contraseña
            </label>
            <div class="relative">
              <input 
                id="contrasena"
                v-model="form.contrasena" 
                :type="verPassword ? 'text' : 'password'" 
                required 
                autocomplete="new-password"
                placeholder="Mínimo 8 caracteres"
                class="w-full px-4 py-3.5 pr-11 bg-[#1C1919] border border-[#302B2A] rounded-lg text-[#F4EFEA] placeholder-[#5E5753] text-sm transition-all duration-200 focus:outline-none focus:bg-[#211D1D] focus:border-[#D99B6A] focus:ring-1 focus:ring-[#D99B6A]"
              />
              <button 
                type="button" 
                @click="verPassword = !verPassword"
                :aria-label="verPassword ? 'Ocultar contraseña' : 'Mostrar contraseña'"
                class="absolute inset-y-0 right-0 pr-3.5 flex items-center text-[#736B66] hover:text-[#D99B6A] transition-colors focus:outline-none cursor-pointer"
              >
                <i :class="verPassword ? 'pi pi-eye-slash' : 'pi pi-eye'" class="text-sm"></i>
              </button>
            </div>
          </div>

          <!-- Mensaje Feedback con borde lateral -->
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

          <!-- Botón Continuar -->
          <div class="pt-2">
            <button 
              type="submit" 
              :disabled="loading"
              class="w-full py-3.5 px-5 bg-[#D99B6A] hover:bg-[#E2A97B] active:translate-y-[1px] text-[#141212] font-semibold text-sm tracking-wide rounded-lg transition-all duration-150 focus:outline-none focus:ring-2 focus:ring-[#D99B6A] focus:ring-offset-2 focus:ring-offset-[#141212] disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center gap-2 cursor-pointer"
            >
              <i v-if="loading" class="pi pi-spin pi-spinner text-sm"></i>
              <span>{{ loading ? 'Enviando código...' : 'Continuar y verificar correo' }}</span>
              <i v-if="!loading" class="pi pi-arrow-right text-xs"></i>
            </button>
          </div>
        </form>

        <!-- PASO 2: Confirmación mediante código de 6 dígitos -->
        <form v-else class="space-y-6" @submit.prevent="handleConfirmarCodigo">
          
          <div class="group">
            <label for="codigo" class="block text-xs font-medium uppercase tracking-wider text-[#B5ACA6] mb-2 group-focus-within:text-[#D99B6A] transition-colors">
              Código de verificación (6 dígitos)
            </label>
            <input 
              id="codigo"
              v-model="codigoInput" 
              type="text" 
              inputmode="numeric"
              pattern="[0-9]*"
              maxlength="6"
              required 
              autocomplete="one-time-code"
              placeholder="000000"
              class="w-full px-4 py-4 bg-[#1C1919] border border-[#302B2A] rounded-lg text-[#F4EFEA] text-center font-mono text-2xl tracking-[0.45em] placeholder-[#453F3D] transition-all duration-200 focus:outline-none focus:bg-[#211D1D] focus:border-[#D99B6A] focus:ring-1 focus:ring-[#D99B6A]"
            />
          </div>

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

          <div class="pt-2 space-y-3">
            <button
              type="submit"
              :disabled="loading"
              class="w-full py-3.5 px-5 bg-[#D99B6A] hover:bg-[#E2A97B] active:translate-y-[1px] text-[#141212] font-semibold text-sm tracking-wide rounded-lg transition-all duration-150 focus:outline-none focus:ring-2 focus:ring-[#D99B6A] focus:ring-offset-2 focus:ring-offset-[#141212] disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center gap-2 cursor-pointer"
            >
              <i v-if="loading" class="pi pi-spin pi-spinner text-sm"></i>
              <span>{{ loading ? 'Verificando...' : 'Confirmar y Crear Cuenta' }}</span>
              <i v-if="!loading" class="pi pi-arrow-right text-xs"></i>
            </button>

            <button
              type="button"
              @click="volverPasoUno"
              class="w-full py-2.5 text-xs font-mono uppercase tracking-wider text-[#8E8580] hover:text-[#F4EFEA] transition-colors flex items-center justify-center gap-2 cursor-pointer"
            >
              Modificar correo o datos
              <i class="pi pi-arrow-left text-sm"></i>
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

const paso = ref(1)
const form = reactive({
  nombre: '',
  correo: '',
  contrasena: ''
})

const codigoInput = ref('')
const tokenVerificacion = ref('')
const verPassword = ref(false)
const loading = ref(false)
const mensaje = reactive({ texto: '', error: false })

const volverPasoUno = () => {
  paso.value = 1
  mensaje.texto = ''
  mensaje.error = false
}

// 1. Enviar solicitud de código
const handleSolicitarCodigo = async () => {
  loading.value = true
  mensaje.texto = ''
  mensaje.error = false

  try {
    const res = await fetch('http://localhost:3000/api/auth/registro/solicitar', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(form)
    })

    const data = await res.json()

    if (!res.ok) throw new Error(data.message || 'Error al solicitar el código')

    tokenVerificacion.value = data.token
    paso.value = 2
    mensaje.texto = ''
  } catch (err) {
    mensaje.error = true
    mensaje.texto = err.message
  } finally {
    loading.value = false
  }
}

// 2. Validar código y registrar
const handleConfirmarCodigo = async () => {
  loading.value = true
  mensaje.texto = ''
  mensaje.error = false

  try {
    const res = await fetch('http://localhost:3000/api/auth/registro/confirmar', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        token: tokenVerificacion.value,
        codigo: codigoInput.value
      })
    })

    const data = await res.json()

    if (!res.ok) throw new Error(data.message || 'Código invalido o caducado')
      mensaje.texto = '¡Correo verificado correctamente! Redirigiendo...'
    
    setTimeout(() => {
      router.push('/login')
    }, 1500)

  } catch (err) {
    mensaje.error = true
    mensaje.texto = err.message
  } finally {
    loading.value = false
  }
}
</script>