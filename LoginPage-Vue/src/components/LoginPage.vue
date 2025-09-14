<script setup>
import { ref, computed, onMounted } from 'vue';
import { EyeIcon, EyeSlashIcon, UserCircleIcon } from "@heroicons/vue/24/outline";


//Form State
const email = ref('');
const password = ref ('');
const showPassword = ref(false);
const remember = ref(false);
const formError = ref('');
const loading = ref(false);

const EMAIL_KEY = "login_email"; //Key for Local Storage

const emit = defineEmits(["success", "error"]); //Emit success event on successful login

//Email Validation

const emailError = computed(() => {
  const value = email.value.trim();
  if (!value) return "Email is required";
  const ok = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value);
  return ok ? "" : "Enter a valid email.";
});

//Password Validation
const passwordError = computed(() => {
  if (!password.value) return "Password is required.";
  return password.value.length >= 6 ? "" : "At least 6 characters.";
});

const isValid = computed(() => !emailError.value && !passwordError.value);

//On component mount, check if email is saved in local storage
onMounted(() => {
  const saved = localStorage.getItem(EMAIL_KEY);
  if (saved){
    email.value = saved;
    remember.value = true;
  }
});

//Fake API call to simulate login

function fakeLoginApi({ email, password}) {
  return new Promise ((resolve, reject) => {
    setTimeout(() => {
      if(email === "test@example.com" && password === "password123"){
        resolve({ token: "fake_jwt_token", user: { email}});
      } else {
        reject(new Error("Invalid email or password"));
      }
    }, 800);
  });
}

//Form submission handler
async function onSubmit(){
  if (!isValid.value || loading.value) return;
  formError.value = "";
  loading.value = true;
  try{
    if (remember.value) localStorage.setItem("login_email", email.value);
    else localStorage.removeItem("login_email");

    const res = await fakeLoginApi({ email: email.value, password: password.value});
    emit('success', res);
  } catch (e) {
    const msg = e?.message || "Login Failed.";
    formError.value = msg;
    emit("error", msg);
  } finally {
    loading.value = false;
  }
}

//Shows password in plain text
function togglePassword(){
  showPassword.value = !showPassword.value;
}


</script>

<template>
  <div class="w-full max-w-sm">
    <div class="flex items-center gap-2">
      <h2 class="text-2xl font-semibold tracking-tight text-center">WELCOME</h2>
       <UserCircleIcon class="h-8 w-8 text-green-600"/>
    </div>
      <!-- <div v-if="formError" class="mt-4 rounded-md bg-red-50 p-3 text-sm text-red-700">{{ formError }}</div> -->
      <form class="mt-6 space-y-4" @submit.prevent="onSubmit">
        <div>
          <label for="email" class="block text-sm font-medium">Email</label>
          <input id="email" v-model="email" type="email" autocomplete="email" placeholder="you@example.com" class="mt-1 w-full border-0 border-b-2 border-gray-300 bg-transparent px-0 py-2 
          text-sm outline-none focus:border-green-500 focus:ring-0"/>
          <p v-if="emailError" class="mt-1 text-xs text-red-600"> {{ emailError }}</p>
        </div>

        <div>
          <label for="password" class="block text-sm font-medium">Password</label>
          <div class="relative mt-1">
            <input id="password" v-model="password" :type="showPassword ? 'text' : 'password'" autocomplete="current-password" placeholder="••••••••" class="w-full  
            border-b-2 border-gray-300 bg-transparent px-0 py-2 text-sm outline-none focus:border-green-500 focus:ring-0"/>
            <button type="button" @click="togglePassword" class="absolute inset-y-0 right-0 flex items-center pr-3 text-gray-500 hover:text-gray-700"
            :aria-pressed="showPassword.toString()" aria-label="Toggle Password Visibility" title="Show/Hide">
            <EyeIcon v-if="!showPassword" class="h-5 w-5"/>
            <EyeSlashIcon v-else class="h-5 w-5"/>
          </button>
          </div>
          <p v-if="passwordError" class="mt-1 text-xs text-red-600" >{{ passwordError }}</p>
        </div>

        <div class="flex items-center justify-between text-sm">
          <label class="flex items-center gap-2">
            <input type="checkbox" v-model="remember" class="h-4 w-4 rounded border-gray-300 text-green-600 focus:ring-green-500"/> Remember me
          </label>
          <a href="#" class="text-indigo-600 hover:underline font-semibold">Forgot Password</a>
        </div>

        <button type="submit" :disabled="!isValid || loading" class="w-full rounded-lg bg-green-600 px-4 py-2 text-sm font-medium text-white transition hover:bg-green-700 disabled:cursor-not-allowed
        disabled:opacity-50">
          <span v-if="!loading">Sign in</span>
          <span v-else>Signing in...</span>
        </button>
      </form>

      <div class="mt-4 space-y-1 text-sm">
        <button type="button" class="text-indigo-600 hover:underline font-semibold" @click="$emit('switch-role', 'admin')" title="Later">Login as Admin</button>
        <!-- <div>
          <a href="#" class="text-indigo-600 hover:underline font-semibold">Forgot password</a>
        </div> -->
      </div>
  </div>
</template>

<style scoped>

</style>
