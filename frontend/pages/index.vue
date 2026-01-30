<!-- pages/dashboard/index.vue -->
<script setup>
import { ref, onMounted } from 'vue'
import { useAuthStore } from '~/stores/auth'

const auth = useAuthStore()
const stats = ref({ uploads: 0, evaluations: 0, score: 0 })
const loading = ref(true)

onMounted(async () => {
  // โหลดข้อมูลตัวอย่าง
  setTimeout(() => {
    stats.value = { uploads: 12, evaluations: 5, score: 88 }
    loading.value = false
  }, 800)
})
function logout() {
  auth.logout()
  MapsTo('/login')
}

definePageMeta({
  middleware: 'auth'
})
</script>

<template>
  <v-app>
    <!-- NAVBAR - Futuristic Purple Theme -->
    <v-app-bar class="app-bar-glass" elevation="0">
      <v-app-bar-title class="text-purple-gradient font-weight-black">
        Personnel Evaluation System
      </v-app-bar-title>

      <v-spacer />

      <v-btn icon class="neon-icon">
        <v-icon color="white">mdi-bell-outline</v-icon>
      </v-btn>

      <v-menu>
        <template #activator="{ props }">
          <v-btn icon v-bind="props" class="neon-icon">
            <v-icon color="white" size="large">mdi-account-circle</v-icon>
          </v-btn>
        </template>

        <v-list class="glass-card border-glow">
          <v-list-item title="Profile" prepend-icon="mdi-account" class="text-white" />
          <v-list-item title="Logout" prepend-icon="mdi-logout" class="text-white" @click="logout" />
        </v-list>
      </v-menu>
    </v-app-bar>

    <!-- MAIN CONTENT -->
    <v-main class="bg-gradient">
      <v-container class="py-8">
        <!-- Greeting -->
        <h2 class="text-h4 font-weight-black text-purple-gradient mb-6">
          สวัสดี {{ auth.user?.name || 'ผู้ใช้' }} 👋
        </h2>

        <!-- Stats Cards -->
        <v-row v-if="!loading" dense class="mb-8">
          <v-col cols="12" md="4">
            <v-card class="glass-card border-glow pa-4" elevation="0">
              <v-card-title class="text-white opacity-90">ไฟล์หลักฐาน</v-card-title>
              <v-card-text class="text-h3 font-weight-bold text-purple-gradient">
                {{ stats.uploads }}
              </v-card-text>
            </v-card>
          </v-col>

          <v-col cols="12" md="4">
            <v-card class="glass-card border-glow pa-4" elevation="0">
              <v-card-title class="text-white opacity-90">การประเมินทั้งหมด</v-card-title>
              <v-card-text class="text-h3 font-weight-bold text-purple-gradient">
                {{ stats.evaluations }}
              </v-card-text>
            </v-card>
          </v-col>

          <v-col cols="12" md="4">
            <v-card class="glass-card border-glow pa-4" elevation="0">
              <v-card-title class="text-white opacity-90">คะแนนเฉลี่ย</v-card-title>
              <v-card-text class="text-h3 font-weight-bold text-purple-gradient">
                {{ stats.score }}
              </v-card-text>
            </v-card>
          </v-col>
        </v-row>

        <!-- Loading Skeleton -->
        <v-row v-else dense class="mb-8">
          <v-col v-for="n in 3" :key="n" cols="12" md="4">
            <v-skeleton-loader type="card" class="glass-card" height="140" />
          </v-col>
        </v-row>

        <!-- Action Section -->
        <v-card class="glass-card border-glow pa-6" elevation="0">
          <v-card-title class="text-h5 text-white font-weight-bold mb-4">
            การดำเนินการ
          </v-card-title>
          <v-card-text>
            <v-btn 
              size="x-large" 
              class="mr-4 mb-3 neon-btn font-weight-bold"
            >
              เพิ่มหลักฐาน
            </v-btn>
            <v-btn 
              size="x-large" 
              class="mr-4 mb-3 neon-btn font-weight-bold"
            >
              ตารางการประเมิน
            </v-btn>
            <v-btn 
              size="x-large" 
              variant="tonal" 
              class="mb-3 glow-text font-weight-bold"
              color="purple"
            >
              ดูคู่มือระบบ
            </v-btn>
          </v-card-text>
        </v-card>
      </v-container>
    </v-main>

    <!-- FOOTER -->
    <v-footer class="footer-glass border-top-glow" app>
      <v-spacer />
      <span class="text-caption text-grey-lighten-1 opacity-70">
        © 2025 VEC Skills | Powered by KruOak
      </span>
      <v-spacer />
    </v-footer>
  </v-app>
</template>

<style scoped>
/* Background gradient แบบ futuristic สีม่วง-ดำ */
.bg-gradient {
  background: linear-gradient(135deg, #0f0f1a 0%, #1a0b2e 50%, #2e1a47 100%);
  min-height: 100vh;
}

/* Glassmorphism App Bar */
.app-bar-glass {
  background: rgba(20, 15, 35, 0.7) !important;
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border-bottom: 1px solid rgba(140, 90, 255, 0.3);
}

/* Glassmorphism Cards */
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

.border-top-glow {
  box-shadow: inset 0 1px 20px rgba(140, 90, 255, 0.2);
}

/* Footer Glass */
.footer-glass {
  background: rgba(15, 10, 30, 0.7) !important;
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border-top: 1px solid rgba(140, 90, 255, 0.2);
}

/* Neon Icons */
.neon-icon .v-icon {
  color: white !important;
  opacity: 0.9;
  transition: all 0.3s ease;
}

.neon-icon:hover .v-icon {
  text-shadow: 0 0 12px rgba(180, 120, 255, 0.9);
  opacity: 1;
}

/* Neon Button */
.neon-btn {
  background: linear-gradient(45deg, #8c56ff, #b47aff) !important;
  box-shadow: 0 4px 15px rgba(140, 90, 255, 0.4);
  transition: all 0.3s ease;
  color: white !important;
}

.neon-btn:hover {
  box-shadow: 0 8px 25px rgba(140, 90, 255, 0.7);
  transform: translateY(-2px);
}

/* Purple Gradient Text */
.text-purple-gradient {
  background: linear-gradient(90deg, #b47aff, #e0c3ff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

/* Glow Text */
.glow-text {
  transition: all 0.3s ease;
}

.glow-text:hover {
  text-shadow: 0 0 12px rgba(180, 120, 255, 0.9);
}
</style>