<template>
  <v-app>
    <!-- เพิ่ม gradient สีม่วง-ดำ แบบ futuristic ให้ background ทั้ง app -->
    <v-main class="bg-gradient">
      <v-container class="fill-height" fluid>
        <v-row align="center" justify="center">
          <v-col cols="12" sm="8" md="6" lg="4">

            <!-- Card หลักที่มี glassmorphism + glow effect -->
            <v-card 
              class="elevation-24 rounded-xl pa-6 glass-card border-glow"
              max-width="480"
            >

              <div class="text-center my-6">
                <h2 class="text-h4 font-weight-black text-purple-gradient mb-2">
                  Welcome
                </h2>
                <p class="text-h6 text-white opacity-80">
                  {{ isLogin ? 'Login to system' : 'Register new user' }}
                </p>
              </div>

              <v-window v-model="step">

                <!-- Login Form -->
                <v-window-item :value="1">
                  <v-form ref="loginForm" @submit.prevent="handleLogin">
                    <v-text-field 
                      v-model="loginData.email" 
                      prepend-inner-icon="mdi-email" 
                      label="Email"
                      variant="outlined" 
                      class="mb-4 neon-field" 
                      bg-color="transparent"
                      color="purple-accent"
                    ></v-text-field>

                    <v-text-field 
                      v-model="loginData.password" 
                      prepend-inner-icon="mdi-lock" 
                      label="Password"
                      variant="outlined" 
                      :type="showPass ? 'text' : 'password'"
                      :append-inner-icon="showPass ? 'mdi-eye' : 'mdi-eye-off'"
                      @click:append-inner="showPass = !showPass" 
                      class="mb-6 neon-field"
                      bg-color="transparent"
                      color="purple-accent"
                    ></v-text-field>

                    <v-btn 
                      block 
                      color="purple-accent" 
                      size="x-large" 
                      class="rounded-xl font-weight-bold mb-6 neon-btn"
                      elevation="0"
                      type="submit" 
                      :loading="loading"
                    >
                      Login
                    </v-btn>

                    <div class="text-center">
                      <span class="text-body-1 text-white">Don't have an account? </span>
                      <a href="#" class="text-decoration-none text-purple-accent font-weight-bold glow-text" 
                         @click.prevent="step = 2">
                        Register
                      </a>
                    </div>
                  </v-form>
                </v-window-item>

                <!-- Register Form -->
                <v-window-item :value="2">
                  <v-form ref="registerForm" @submit.prevent="handleRegister">

                    <v-text-field v-model="regData.email" prepend-inner-icon="mdi-email" label="Email"
                      variant="outlined" density="compact" class="mb-3 neon-field" 
                      bg-color="transparent" color="purple"></v-text-field>

                    <v-text-field v-model="regData.password" prepend-inner-icon="mdi-lock" label="Password"
                      variant="outlined" density="compact" type="password" class="mb-3 neon-field"
                      bg-color="transparent" color="purple"></v-text-field>

                    <v-text-field v-model="regData.name_th" prepend-inner-icon="mdi-account" label="Name (TH)"
                      variant="outlined" density="compact" class="mb-3 neon-field"
                      bg-color="transparent" color="purple"></v-text-field>

                    <v-select v-model="regData.department_id" :items="data_departments" item-title="name_th"
                      item-value="id" prepend-inner-icon="mdi-domain" label="Department" variant="outlined"
                      density="compact" class="mb-3 neon-field" bg-color="transparent" color="purple"
                      :loading="loadingData"></v-select>

                    <v-select v-model="regData.org_group_id" :items="org_groups" item-title="name_th" item-value="id"
                      prepend-inner-icon="mdi-office-building" label="Org Group" variant="outlined"
                      density="compact" class="mb-6 neon-field" bg-color="transparent" color="purple"
                      :loading="loadingData"></v-select>

                    <v-btn 
                      block 
                      color="purple" 
                      size="x-large" 
                      class="rounded-xl font-weight-bold neon-btn"
                      elevation="0"
                      type="submit" 
                      :loading="loading"
                    >
                      Create User
                    </v-btn>

                    <div class="text-center mt-6">
                      <span class="text-body-1 text-white">Back to login? </span>
                      <a href="#" class="text-decoration-none text-purple font-weight-bold glow-text"
                        @click.prevent="step = 1">
                        Login
                      </a>
                    </div>
                  </v-form>
                </v-window-item>

              </v-window>
            </v-card>

            <v-snackbar v-model="snackbar.show" :color="snackbar.color" location="top" timeout="4000">
              {{ snackbar.text }}
              <template v-slot:actions>
                <v-btn variant="text" @click="snackbar.show = false">Close</v-btn>
              </template>
            </v-snackbar>

          </v-col>
        </v-row>
      </v-container>
    </v-main>
  </v-app>
</template>

<style scoped>
/* Background gradient แบบ futuristic สีม่วง-ดำ */
.bg-gradient {
  background: linear-gradient(135deg, #0f0f1a 0%, #1a0b2e 50%, #2e1a47 100%);
  min-height: 100vh;
}

/* Glassmorphism card + subtle purple glow */
.glass-card {
  background: rgba(20, 15, 35, 0.65);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border: 1px solid rgba(140, 90, 255, 0.3);
}

.border-glow {
  box-shadow: 
    0 0 20px rgba(140, 90, 255, 0.4),
    0 0 40px rgba(140, 90, 255, 0.2),
    inset 0 0 20px rgba(140, 90, 255, 0.1);
}

/* Neon-style text fields */
.neon-field :deep(.v-field__outline) {
  --v-field-border-opacity: 0.4;
  border-color: rgba(180, 120, 255, 0.6);
  transition: all 0.3s ease;
}

.neon-field :deep(.v-field--focused .v-field__outline) {
  border-color: #b47aff;
  box-shadow: 0 0 12px rgba(180, 120, 255, 0.6);
}

/* Force icons + label + input text เป็นสีขาว */
.neon-field :deep(.v-icon) {
  color: white !important;
  opacity: 1;
}

.neon-field :deep(.v-label) {
  color: white !important;
  opacity: 0.9;
}

.neon-field :deep(.v-field__input) {
  color: white !important;
}

/* เมื่อ focus ให้ label ยังคงเป็นสีขาวชัด */
.neon-field :deep(.v-field--focused .v-label) {
  color: white !important;
}

/* Neon button with hover glow */
.neon-btn {
  background: linear-gradient(45deg, #8c56ff, #b47aff) !important;
  box-shadow: 0 4px 15px rgba(140, 90, 255, 0.4);
  transition: all 0.3s ease;
}

.neon-btn:hover {
  box-shadow: 0 8px 25px rgba(140, 90, 255, 0.7);
  transform: translateY(-2px);
}

/* Purple gradient text for title */
.text-purple-gradient {
  background: linear-gradient(90deg, #b47aff, #e0c3ff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

/* Glow text for links */
.glow-text {
  transition: all 0.3s ease;
}

.glow-text:hover {
  text-shadow: 0 0 12px rgba(180, 120, 255, 0.9);
}
</style>
<script setup>
import { ref, computed, reactive, onMounted } from 'vue' // เพิ่ม onMounted
import axios from 'axios'
import { useAuthStore } from '~/stores/auth'

definePageMeta({
  layout: false
})

// --- State Variables ---
const step = ref(1)
const showPass = ref(false)
const loading = ref(false)
const loadingData = ref(false) // loading สำหรับตอนดึงข้อมูล Dropdown
const isLogin = computed(() => step.value === 1)
const authStore = useAuthStore() // ✅ 2. เรียกใช้
const router = useRouter()

// ตัวแปรสำหรับเก็บข้อมูล Dropdown
const data_departments = ref([])
const org_groups = ref([])

// ข้อมูลสำหรับ Login
const loginData = reactive({
  email: '',
  password: ''
})

// ข้อมูลสำหรับ Register
const regData = reactive({
  email: '',
  password: '',
  name_th: '',
  department_id: null, // เปลี่ยนค่าเริ่มต้นเป็น null เพื่อให้ Select แสดง label สวยๆ
  org_group_id: null
})

// แจ้งเตือน (Snackbar)
const snackbar = reactive({
  show: false,
  text: '',
  color: 'success'
})

// --- Functions ---

// ฟังก์ชันดึงข้อมูล Dropdown (ทำงานเมื่อเปิดหน้าเว็บ)
const fetchDropdownData = async () => {
  loadingData.value = true
  try {
    // ยิงพร้อมกัน 2 API เพื่อความเร็ว (ใส่ path ให้ตรงกับ Backend ของนาย)
    const [deptRes, orgRes] = await Promise.all([
      axios.get('http://localhost:7000/api/users/departments_show_all'),
      axios.get('http://localhost:7000/api/users/org_groups_show_all')
    ])

    // รับค่าลงตัวแปร
    data_departments.value = deptRes.data.data_departments
    org_groups.value = orgRes.data.data_org_groups

    console.log('Departments loaded:', data_departments.value)
    console.log('Org Groups loaded:', org_groups.value)

  } catch (error) {
    console.error('Error fetching dropdown data:', error)
    showSnackbar('ไม่สามารถดึงข้อมูลแผนกหรือกลุ่มงานได้', 'error')
  } finally {
    loadingData.value = false
  }
}

// เรียกใช้ function ดึงข้อมูลตอน Component ถูก Mount
onMounted(() => {
  fetchDropdownData()
})

// 1. ฟังก์ชัน Login
const handleLogin = async () => {
  loading.value = true
  try {
    const response = await axios.post('http://localhost:7000/api/auth/login', {
      email: loginData.email,
      password: loginData.password
    })

    authStore.setAuth(response.data.token, response.data.user)

    showSnackbar('Login Successful!', 'success')

    // เช็ค Role
    const role = authStore.user?.role // หรือ response.data.user.role

    // ✅ แก้ไขเงื่อนไขให้เป็น if - else if - else
    if (role === 'admin') {
      await router.push('/') // ใช้ await เพื่อความชัวร์
    } else if (role === 'evaluatee') {
      await router.push('/EvidenceSubmission')  
    }  else if (role === 'evaluator') {
      await router.push('/evaluation_index') 
    }else {
      // กรณี Login ผ่านแต่ไม่มี Role หรือเป็น Role อื่น
      // ไม่ควรส่งกลับไปหน้า Login ซ้ำ (เพราะ Login ผ่านแล้ว) อาจจะไปหน้าแรกแทน
      await router.push('/')
    }
  } catch (error) {
    console.error('Login Error:', error)
    showSnackbar('Login Failed: ' + (error.response?.data?.message || error.message), 'error')
  } finally {
    loading.value = false
  }
}

// 2. ฟังก์ชัน Register
const handleRegister = async () => {
  loading.value = true
  try {
    const payload = {
      email: regData.email,
      password: regData.password,
      name_th: regData.name_th,
      department_id: regData.department_id,
      org_group_id: regData.org_group_id
    }

    const response = await axios.post('http://localhost:7000/api/users/create', payload)

    console.log('Register Success:', response.data)
    showSnackbar('User Created Successfully!', 'success')

    setTimeout(() => {
      step.value = 1
    }, 1500)

  } catch (error) {
    console.error('Register Error:', error)
    showSnackbar('Registration Failed: ' + (error.response?.data?.message || error.message), 'error')
  } finally {
    loading.value = false
  }
}

const showSnackbar = (text, color) => {
  snackbar.text = text
  snackbar.color = color
  snackbar.show = true
}
</script>