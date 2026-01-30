<script setup>
import { ref, onMounted, computed } from 'vue' // ✅ เพิ่ม computed
import { useRouter } from 'vue-router'
import { useMenu } from '~/composables/useMenu'
import { useAuthStore } from '~/stores/auth'   // ✅ เพิ่มบรรทัดนี้

const router = useRouter()
const drawer = ref(true)
const authStore = useAuthStore() // ✅ เพิ่มบรรทัดนี้ ไม่งั้นใช้ authStore ไม่ได้

// ดึง Role จาก Store
const role = computed(() => authStore.user?.role || '')

// เรียกใช้ Composable
const { menu } = useMenu(role)

// ข้อมูลโปรไฟล์
const userProfile = computed(() => ({
  name: authStore.user?.name_th || 'Guest',
  email: authStore.user?.email || '',
  initials: (authStore.user?.name_th || 'G').charAt(0)
}))

onMounted(() => {
  authStore.hydrateFromStorage()
})

// ฟังก์ชัน Logout (ใช้ของ Store ดีกว่า Manual)
const logout = () => {
  authStore.logout()
  router.push('/login')
}
</script>

<template>
  <v-app>
    <!-- SIDEBAR - Futuristic Purple Glassmorphism -->
    <v-navigation-drawer
      v-model="drawer"
      width="280"
      elevation="0"
      class="sidebar-glass border-e border-glow"
      permanent
    >
      <div class="pa-6 d-flex align-center">
        <v-avatar color="purple" class="mr-4" rounded="lg" size="48">
          <v-icon icon="mdi-shield-account" color="white" size="28"></v-icon>
        </v-avatar>
        <div>
          <div class="text-h6 font-weight-black text-purple-gradient">VEC Evaluation</div>
          <div class="text-caption text-grey-lighten-2 opacity-70">System v1.0</div>
        </div>
      </div>

      <v-divider class="mx-4 border-opacity-30" color="purple"></v-divider>

      <v-list density="comfortable" nav class="mt-4 px-4">
        <template v-for="(section, i) in menu" :key="i">
          <div
            v-if="section.label"
            class="px-4 py-3 text-overline text-purple-lighten-1 font-weight-bold opacity-80"
          >
            {{ section.label }}
          </div>

          <v-list-item
            v-for="(it, j) in section.items"
            :key="j"
            :to="it.to"
            :prepend-icon="it.icon"
            :title="it.label"
            rounded="xl"
            class="mb-2 sidebar-item"
            active-class="active-sidebar-item"
          >
            <template v-slot:prepend>
              <v-icon class="sidebar-icon">{{ it.icon }}</v-icon>
            </template>
          </v-list-item>
        </template>
      </v-list>

      <template v-slot:append>
        <div class="pa-6">
          <v-btn
            block
            size="large"
            class="neon-btn font-weight-bold"
            prepend-icon="mdi-logout"
            @click="logout"
          >
            ออกจากระบบ
          </v-btn>
        </div>
      </template>
    </v-navigation-drawer>

    <!-- APP BAR - Glassmorphism Purple -->
    <v-app-bar class="app-bar-glass border-b border-glow" elevation="0">
      <v-app-bar-nav-icon @click="drawer = !drawer" class="neon-icon">
        <v-icon color="white">mdi-menu</v-icon>
      </v-app-bar-nav-icon>

      <v-toolbar-title class="text-h6 font-weight-black text-purple-gradient ml-4">
        ระบบประเมินบุคลากร
      </v-toolbar-title>

      <v-spacer />

      <!-- User Menu -->
      <v-menu location="bottom end" transition="slide-y-transition">
        <template v-slot:activator="{ props }">
          <v-btn icon v-bind="props" class="neon-icon">
            <v-avatar color="purple" size="40">
              <span class="text-button font-weight-bold text-white">
                {{ userProfile.initials }}
              </span>
            </v-avatar>
          </v-btn>
        </template>

        <v-card class="glass-card border-glow" min-width="280" rounded="xl">
          <v-list class="py-4">
            <v-list-item>
              <template v-slot:prepend>
                <v-avatar color="purple" size="48" class="mr-4">
                  <span class="text-h6 font-weight-bold text-white">
                    {{ userProfile.initials }}
                  </span>
                </v-avatar>
              </template>
              <v-list-item-title class="text-white font-weight-bold">
                {{ userProfile.name }}
              </v-list-item-title>
              <v-list-item-subtitle class="text-grey-lighten-2">
                {{ userProfile.email }}
              </v-list-item-subtitle>
            </v-list-item>

            <v-divider class="mx-4 my-3 border-opacity-30" color="purple"></v-divider>

            <v-list-item
              prepend-icon="mdi-logout"
              title="ออกจากระบบ"
              color="error"
              class="text-white"
              @click="logout"
            />
          </v-list>
        </v-card>
      </v-menu>
    </v-app-bar>

    <!-- MAIN CONTENT -->
    <v-main class="bg-gradient">
      <v-container fluid class="py-8 px-8">
        <slot />
      </v-container>

      <v-footer class="footer-glass text-center py-4" app>
        <span class="text-caption text-grey-lighten-2 opacity-70">
          © 2025 VEC Skills — Evaluation System | Powered by KruOak
        </span>
      </v-footer>
    </v-main>
  </v-app>
</template>

<style scoped>
/* Futuristic Purple-Black Gradient Background */
.bg-gradient {
  background: linear-gradient(135deg, #0f0f1a 0%, #1a0b2e 50%, #2e1a47 100%);
  min-height: 100vh;
}

/* Glassmorphism Sidebar */
.sidebar-glass {
  background: rgba(20, 15, 35, 0.7) !important;
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
}

/* Glassmorphism App Bar */
.app-bar-glass {
  background: rgba(20, 15, 35, 0.75) !important;
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border-bottom: 1px solid rgba(140, 90, 255, 0.3) !important;
}

/* Glassmorphism Footer */
.footer-glass {
  background: rgba(15, 10, 30, 0.6) !important;
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
}

/* Glassmorphism Card (for user menu dropdown) */
.glass-card {
  background: rgba(20, 15, 35, 0.8);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border: 1px solid rgba(140, 90, 255, 0.3);
}

/* Purple Glow Border */
.border-glow {
  box-shadow: 
    0 0 20px rgba(140, 90, 255, 0.4),
    inset 0 0 15px rgba(140, 90, 255, 0.1);
}

.border-b {
  border-bottom: 1px solid rgba(140, 90, 255, 0.3);
}

.border-e {
  border-right: 1px solid rgba(140, 90, 255, 0.3);
}

/* Sidebar Menu Items */
.sidebar-item {
  color: rgba(255, 255, 255, 0.8) !important;
  transition: all 0.3s ease;
}

.sidebar-item:hover {
  background: rgba(140, 90, 255, 0.15);
  color: white !important;
  transform: translateX(8px);
}

.active-sidebar-item {
  background: linear-gradient(90deg, rgba(140, 90, 255, 0.3), transparent);
  color: white !important;
  font-weight: bold;
}

.sidebar-icon {
  color: rgba(255, 255, 255, 0.8);
  transition: all 0.3s ease;
}

.active-sidebar-item .sidebar-icon,
.sidebar-item:hover .sidebar-icon {
  color: #e0c3ff !important;
  text-shadow: 0 0 10px rgba(180, 120, 255, 0.7);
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
  transform: translateY(-3px);
}

/* Neon Icon Glow */
.neon-icon .v-icon {
  color: white !important;
  transition: all 0.3s ease;
}

.neon-icon:hover .v-icon {
  text-shadow: 0 0 12px rgba(180, 120, 255, 0.9);
}

/* Purple Gradient Text */
.text-purple-gradient {
  background: linear-gradient(90deg, #b47aff, #e0c3ff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
/* desktop ปกติ */
.container {
  width: 1200px;
  margin: auto;
}

/* มือถือ */
@media (max-width: 768px) {
  .container {
    width: 100%;
    padding: 10px;
  }
}

</style>