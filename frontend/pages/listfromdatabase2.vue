<template>
  <v-container fluid class="bg-grey-darken-4 h-screen text-white">

    <!-- ===== Header ===== -->
    <v-card class="mb-4" elevation="6" rounded="lg" color="grey-darken-3">
      <div class="d-flex align-center pa-4 bg-deep-purple-darken-4 text-white">
        <v-avatar color="deep-purple-darken-2" class="mr-3" size="48">
          <v-icon icon="mdi-shape-plus" color="white" size="large" />
        </v-avatar>

        <div>
          <div class="text-h6 font-weight-bold">ระบบจัดการหมวดหมู่วิชาชีพ</div>
          <div class="text-caption text-grey-lighten-2">
            Vocational Categories Management
          </div>
        </div>

        <v-spacer />

        <v-btn
          color="grey-darken-3"
          variant="flat"
          prepend-icon="mdi-logout"
          size="small"
          class="text-white"
          @click="logout"
        >
          ออกจากระบบ
        </v-btn>
      </div>
    </v-card>

    <!-- ===== Table ===== -->
    <v-card elevation="6" rounded="lg" color="grey-darken-3" class="text-white">
      <v-data-table
        :headers="headers"
        :items="categories"
        :search="search"
        :loading="loading"
        hover
        class="rounded-lg"
      >

        <!-- Toolbar -->
        <template v-slot:top>
          <v-toolbar flat color="grey-darken-4" class="px-3 text-white">
            <v-text-field
              v-model="search"
              label="ค้นหาชื่อ หรือ รหัส..."
              density="compact"
              variant="outlined"
              prepend-inner-icon="mdi-magnify"
              hide-details
              color="deep-purple"
              bg-color="grey-darken-3"
              class="text-white"
              style="max-width: 350px"
            />
            <v-spacer />
            <v-btn
              color="deep-purple-darken-2"
              variant="flat"
              prepend-icon="mdi-plus-circle"
              rounded="lg"
              class="text-white"
              @click="add"
            >
              เพิ่มหมวดหมู่ใหม่
            </v-btn>
          </v-toolbar>
        </template>

        <!-- Code -->
        <template v-slot:item.code="{ value }">
          <v-chip
            color="deep-purple-darken-2"
            variant="flat"
            size="small"
            class="font-weight-bold text-white"
          >
            <v-icon start icon="mdi-barcode" size="x-small" />
            {{ value }}
          </v-chip>
        </template>

        <!-- Name -->
        <template v-slot:item.name_th="{ value }">
          <span class="text-white font-weight-medium">{{ value }}</span>
        </template>

        <!-- Actions -->
        <template v-slot:item.actions="{ item }">
          <div class="d-flex justify-end">
            <v-btn
              icon="mdi-pencil"
              variant="text"
              color="deep-purple-lighten-2"
              @click="edit(item.raw.id)"
            />
            <v-btn
              icon="mdi-delete"
              variant="text"
              color="red-lighten-1"
              @click="remove(item.raw.id)"
            />
          </div>
        </template>

        <!-- No data -->
        <template v-slot:no-data>
          <div class="pa-8 text-center text-grey-lighten-2">
            <v-icon size="64" class="mb-2">mdi-database-search-outline</v-icon>
            <div class="text-h6">ไม่พบข้อมูล</div>
            <v-btn
              color="deep-purple"
              variant="outlined"
              rounded="lg"
              prepend-icon="mdi-refresh"
              class="mt-4 text-white"
              @click="fetchData"
            >
              โหลดข้อมูลใหม่
            </v-btn>
          </div>
        </template>
      </v-data-table>
    </v-card>

    <!-- ===== Dialog ===== -->
    <v-dialog v-model="dialog" max-width="500px">
      <v-card rounded="xl" elevation="10" color="grey-darken-3" class="text-white">
        <v-toolbar
          :color="isEditing ? 'deep-purple-darken-3' : 'deep-purple-darken-4'"
        >
          <v-toolbar-title class="font-weight-bold text-white">
            <v-icon
              :icon="isEditing ? 'mdi-pencil-box-multiple' : 'mdi-plus-box-multiple'"
              start
            />
            {{ isEditing ? 'แก้ไขข้อมูลหมวดหมู่' : 'เพิ่มหมวดหมู่ใหม่' }}
          </v-toolbar-title>
          <v-btn icon="mdi-close" variant="text" color="white" @click="dialog = false" />
        </v-toolbar>

        <v-card-text class="pa-6">
          <v-text-field
            v-model="formModel.code"
            label="รหัสหมวดหมู่"
            variant="outlined"
            color="deep-purple"
            bg-color="grey-darken-4"
            class="text-white mb-4"
          />
          <v-text-field
            v-model="formModel.name_th"
            label="ชื่อหมวดหมู่ (ภาษาไทย)"
            variant="outlined"
            color="deep-purple"
            bg-color="grey-darken-4"
            class="text-white"
          />
        </v-card-text>

        <v-card-actions class="px-4 pb-4">
          <v-spacer />
          <v-btn variant="text" color="grey-lighten-1" @click="dialog = false">
            ยกเลิก
          </v-btn>
          <v-btn
            color="deep-purple-darken-2"
            variant="flat"
            class="text-white"
            prepend-icon="mdi-content-save-check"
            @click="save"
          >
            {{ isEditing ? 'อัปเดตข้อมูล' : 'บันทึกข้อมูล' }}
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

  </v-container>
</template>


<script setup>
import { onMounted, ref, shallowRef, toRef } from 'vue'
import { useRouter } from 'vue-router' 
import axios from 'axios'

const router = useRouter()
const search = ref('') // ตัวแปรสำหรับค้นหา
const loading = ref(false) // ตัวแปร Loading

function createNewRecord() {
  return {
    code: '',
    name_th: '',
  }
}

const formModel = ref(createNewRecord())
const dialog = shallowRef(false)
const isEditing = toRef(() => !!formModel.value.id)
const categories = ref([]); 

// ปรับ Header ให้สวยงามและจัดตำแหน่ง
const headers = [
  { title: 'ลำดับ (ID)', key: 'id', align: 'start', width: '100px' },
  { title: 'รหัสหมวดหมู่ (CODE)', key: 'code', align: 'start', width: '150px' },
  { title: 'ชื่อหมวดหมู่', key: 'name_th', align: 'start' },
  { title: 'วันที่สร้าง', key: 'created_at', align: 'end', width: '200px' },
  { title: 'จัดการ', key: 'actions', align: 'end', sortable: false, width: '120px' },
]

// --- 1. Fetch Data ---
const fetchData = async () => {
  loading.value = true
  try {
    // *หมายเหตุ: ตรวจสอบ URL API อีกครั้งว่าใช้ path ไหนแน่ ระหว่าง 'users/list_all' หรือ 'cat/list_all'
    const { data } = await axios.get("http://localhost:7000/api/users/list_all");
    categories.value = data.list; 
  } catch (error) {
    console.error("Error fetching data:", error);
  } finally {
    loading.value = false
  }
}

onMounted(async () => {
  const token = localStorage.getItem('token')
  if (!token) {
    router.push('/login')
    return
  }
  await fetchData(); 
})

function add() {
  formModel.value = createNewRecord()
  dialog.value = true
}

async function edit(id) {
  const found = categories.value.find(c => c.id === id)
  if(found) {
    formModel.value = {
        id: found.id,
        code: found.code,
        name_th: found.name_th,
        created_at: found.created_at,
    }
    dialog.value = true
  }
}

const logout = () => {
  localStorage.removeItem('token')
  router.push('/login')
}

async function remove(id) {
  const ok = confirm("คุณต้องการลบข้อมูลนี้ใช่หรือไม่?")
  if (!ok) return
  
  loading.value = true
  try {
    await axios.delete(`http://localhost:7000/api/cat/catdelete/${id}`)
    await fetchData(); 
  } catch (error) {
    console.error(error)
  } finally {
    loading.value = false
  }
}

async function save() {
  try {
    if (isEditing.value) {
        await axios.put("http://localhost:7000/api/cat/updateCatigory", formModel.value)
    } else {
        await axios.post("http://localhost:7000/api/cat/createCatigory", formModel.value)
    }
    await fetchData();
    dialog.value = false
  } catch (error) {
    console.error(error)
  }
}
</script>