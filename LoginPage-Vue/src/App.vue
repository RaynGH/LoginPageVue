<script setup>
import LoginPage from './components/LoginPage.vue'
import { ref, onMounted } from 'vue';

const toasts = ref([]);
const TOAST_TTL = 3500;

function pushToast({ type = "success", title = "", message = ""}){
  const id = Date.now() + Math.random();
  toasts.value.push({ id, type, title, message });
  setTimeout(() => removeToast(id), TOAST_TTL);
}

function removeToast(id){
  toasts.value = toasts.value.filter (t => t.id !== id);
}

//Log in handler if user successfully logs in
function handleLoginSuccess(payload){
  pushToast({
    type: "success",
    tite: "Login Successful",
    message: `Welcome, ${payload?.user?.email || "user"}!`
  });
}

function handleLoginError(msg){
  pushToast({
    type: "error",
    title: "Login Failed",
    message: msg || "Invalid email or password."
  });
}

</script>

<template>
  <main class="min-h screen">
    <div class="grid min-h-screen grid-cols-1 lg:grid-cols-2">
      <section class="relative hidden items-center justify-center p-8 lg:flex lg:border-r lg:border-gray-200 bg-green-700">
        <!-- <h1 class="text-4xl font-bold tracking-tight"> USER </h1> -->
      </section>
      <section class="flex items-center justify-center p-8 bg-white">  
        <LoginPage @success="handleLoginSuccess" @error="handleLoginError" />
      </section>
    </div>

    <!-- Toast Notifications -->
     <div class="pointer-events-none fixed right-4 top-4 z-50 space-y-3">
      <TransitionGroup name="toast" tag="div">
        <div
          v-for="t in toasts"
          :key="t.id"
          class="pointer-events-autp w-80 rounded-lg border p-3 shadow-lg"
          :class="t.type === 'success' ? 'border-green-200 bg-white' : 'border-red-200 bg-white'" role="status" aria-live="polite"
        >
          <div class="flex items-start gap-3">
            <div :class="[ 'mt-1 h-2.5 w-2.5 rounded-full', t.type === 'success' ? 'bg-green-500' : 'text-red-500']"></div>
            <div class="flex-1">
              <p class="text-sm font-semibold" :class="t.type === 'success' ? 'text-green-700' : 'text-red-700'">{{ t.title }}</p>
              <p class="mt-0.5 text-sm text-gray-700">{{ t.message }}</p>
            </div>
            <button class="ml-2 rounded p-1 text-gray-500 hover:bg-gray-100" @click="removeToast(t.id)" aria-label="Dismiss notification">✖</button>
          </div>
      </div>
      </TransitionGroup>

    </div>
     
  </main>
</template>

<style scoped>
.toast-enter-from, .toast-leave-to {
  opacity: 0;
  transform: translateY(-6px);
}

.toast-enter-active, .toast-leave-active{
  transition: all .18s ease;
}
</style>
