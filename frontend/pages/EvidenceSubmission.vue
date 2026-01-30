<template>
  <v-container class="dark-purple-bg">

    <!-- LOADING -->
    <v-overlay :model-value="loading" class="align-center justify-center">
      <v-progress-circular color="deep-purple-accent-2" indeterminate size="64" />
    </v-overlay>

    <!-- HEADER -->
    <v-row class="mb-4">
      <v-col cols="12">
        <div class="d-flex align-center">
          <v-avatar color="deep-purple-darken-2" class="mr-3">
            <span class="text-white text-h6">{{ userInitials }}</span>
          </v-avatar>
          <div>
            <h2 class="text-h5 font-weight-bold text-white">
              ส่งผลงานการประเมิน
            </h2>
            <div class="text-caption text-grey-lighten-2">
              ผู้รับการประเมิน: {{ currentUser.name_th }} |
              แผนก: {{ currentUser.dept_id || '-' }}
            </div>
          </div>
        </div>
      </v-col>
    </v-row>

    <div v-if="!loading">

      <v-expansion-panels multiple variant="accordion">

        <v-expansion-panel
          v-for="(topic, tIndex) in evaluationData"
          :key="topic.id"
          elevation="2"
          class="dark-card"
        >
          <!-- TITLE -->
          <v-expansion-panel-title>
            <div class="d-flex align-center w-100 mr-2">
              <span class="text-subtitle-1 font-weight-bold text-deep-purple-accent-2 mr-auto">
                {{ topic.title_th }}
              </span>

              <v-chip
                size="small"
                :color="isTopicComplete(topic) ? 'success' : 'grey-darken-2'"
                variant="tonal"
                class="ml-2"
              >
                {{ getTopicProgress(topic) }}
              </v-chip>
            </div>
          </v-expansion-panel-title>

          <!-- CONTENT -->
          <v-expansion-panel-text>
            <v-list lines="two" class="pa-0 dark-list">

              <template v-for="(indicator, iIndex) in topic.indicators" :key="indicator.id">
                <v-list-item class="px-0">

                  <!-- LEFT -->
                  <div class="mb-2">
                    <v-list-item-title class="font-weight-medium mb-1 text-wrap text-white">
                      <v-chip size="x-small" color="deep-purple-accent-2" label class="mr-2">
                        {{ indicator.code }}
                      </v-chip>
                      {{ indicator.name_th }}
                    </v-list-item-title>

                    <v-list-item-subtitle class="text-wrap text-grey-lighten-2">
                      {{ indicator.description }}
                    </v-list-item-subtitle>

                    <!-- UPLOADED FILES -->
                    <div
                      v-if="indicator.uploaded_files?.length"
                      class="d-flex flex-wrap gap-2 mt-2"
                    >
                      <v-chip
                        v-for="file in indicator.uploaded_files"
                        :key="file.id"
                        color="success"
                        variant="tonal"
                        size="small"
                        closable
                        @click:close="deleteFile(file.id, indicator)"
                      >
                        <v-icon icon="mdi-file-check" start />
                        {{ file.file_name }}
                      </v-chip>
                    </div>
                  </div>

                  <!-- RIGHT -->
                  <template v-slot:append>
                    <div class="d-flex align-center mt-2 upload-zone">

                      <v-select
                        v-if="indicator.allowed_evidence.length > 1"
                        v-model="indicator.selectedEvidenceType"
                        :items="indicator.allowed_evidence"
                        item-title="name_th"
                        item-value="id"
                        label="เลือกประเภท"
                        density="compact"
                        variant="outlined"
                        color="deep-purple-accent-2"
                        hide-details
                        style="width: 160px"
                      />

                      <div
                        v-else
                        class="text-right d-flex flex-column align-end justify-center fixed-evidence"
                      >
                        <span class="text-caption text-grey-lighten-2">
                          สิ่งที่ต้องส่ง:
                        </span>
                        <v-chip size="x-small" variant="tonal" color="grey-darken-3">
                          {{ indicator.allowed_evidence[0]?.name_th || 'เอกสาร' }}
                        </v-chip>
                      </div>

                      <v-file-input
                        v-model="indicator.tempFile"
                        :loading="uploadingId === indicator.id"
                        :disabled="uploadingId === indicator.id"
                        label="เลือกไฟล์..."
                        prepend-inner-icon="mdi-paperclip"
                        variant="outlined"
                        density="compact"
                        color="deep-purple-accent-2"
                        hide-details
                        single-line
                        @update:modelValue="handleFileUpload(indicator)"
                        style="flex: 1"
                      />
                    </div>
                  </template>

                </v-list-item>

                <v-divider
                  v-if="iIndex < topic.indicators.length - 1"
                  class="my-2"
                />
              </template>

            </v-list>
          </v-expansion-panel-text>
        </v-expansion-panel>

      </v-expansion-panels>

      <v-alert
        v-if="evaluationData.length === 0"
        type="info"
        variant="tonal"
        class="mt-4"
      >
        ไม่พบรายการประเมินสำหรับปีการศึกษานี้
      </v-alert>
    </div>

  </v-container>
</template>
<style scoped>
.dark-purple-bg {
  background-color: #121212;
  min-height: 100vh;
}

.dark-card {
  background-color: #1e1e2f;
  color: white;
}

.dark-list {
  background-color: transparent;
}

.upload-zone {
  width: 100%;
  min-width: 350px;
  gap: 10px;
}

.fixed-evidence {
  width: 140px;
}

.text-deep-purple-accent-2 {
  color: #b388ff;
}
</style>

<script>
import axios from 'axios';

export default {
  name: "EvidenceSubmission",
  data() {
    return {
      currentUser: { name_th: 'User', role: '', dept_id: '', id: null },
      currentPeriodId: null, 
      currentPeriodName: '', 
      token: '',
      loading: true, // ✅ เริ่มต้นเป็น true เพื่อกัน Hydration Mismatch
      uploadingId: null,
      evaluationData: []
    };
  },
  computed: {
    userInitials() {
      return this.currentUser.name_th ? this.currentUser.name_th.charAt(0) : 'U';
    }
  },
  mounted() {
    this.initPage();
  },
  methods: {
    getTopicProgress(topic) {
      if (!topic.indicators) return '0/0';
      const completed = topic.indicators.filter(i => i.uploaded_files && i.uploaded_files.length > 0).length;
      return `${completed} / ${topic.indicators.length}`;
    },
    isTopicComplete(topic) {
      if (!topic.indicators) return false;
      const completed = topic.indicators.filter(i => i.uploaded_files && i.uploaded_files.length > 0).length;
      return completed === topic.indicators.length && topic.indicators.length > 0;
    },
    parseJwt(token) {
      try {
        const base64Url = token.split('.')[1];
        const base64 = base64Url.replace(/-/g, '+').replace(/_/g, '/');
        const jsonPayload = decodeURIComponent(window.atob(base64).split('').map(function (c) {
          return '%' + ('00' + c.charCodeAt(0).toString(16)).slice(-2);
        }).join(''));
        return JSON.parse(jsonPayload);
      } catch (e) {
        return {};
      }
    },

    async initPage() {
      const token = localStorage.getItem('token');
      if (!token) {
        alert('กรุณาเข้าสู่ระบบก่อน');
        this.$router.push('/login');
        return;
      }
      this.token = token;

      // จัดการ User Info
      const userStr = localStorage.getItem('user_info');
      if (userStr) {
        try { this.currentUser = JSON.parse(userStr); } catch (e) { }
      }
      if (!this.currentUser.id) {
        const decoded = this.parseJwt(token);
        this.currentUser = {
          id: decoded.id || decoded.sub,
          name_th: decoded.name || decoded.username || 'ผู้ใช้งาน',
          dept_id: decoded.dept_id || '-',
          role: decoded.role || 'user'
        };
      }

      // ดึงปีการศึกษา
      try {
        const periodRes = await axios.get('http://localhost:7000/api/evaluatee/current-period');
        this.currentPeriodId = periodRes.data.id;
        this.currentPeriodName = periodRes.data.period_name;

        console.log("Current Period:", this.currentPeriodName, "(ID:", this.currentPeriodId, ")");

        // ✅ เรียกแค่ตรงนี้พอ (เมื่อได้ ID แล้ว)
        await this.fetchEvaluationData();

      } catch (error) {
        console.error("Failed to get period:", error);
        // ถ้าดึงปีไม่ได้ อาจจะ alert หรือ fallback ไปค่า default
        alert("หมดเวลาส่งผลการประเมิน หรือ เกิดปัญหาทางเทคนิค โปรดติดต่อ แอดมิน");
        this.loading = false; // ปิด loading ด้วยไม่งั้นหมุนค้าง
      }
    },

    async fetchEvaluationData() {
      // ไม่ต้อง this.loading = true ตรงนี้ เพราะมัน true มาตั้งแต่ต้นแล้ว หรือถูกจัดการใน initPage
      try {
        const response = await axios.get('http://localhost:7000/api/evaluatee/form-data', {
          headers: { Authorization: `Bearer ${this.token}` },
          // ✅ แก้ตรงนี้: ใช้ตัวแปร currentPeriodId แทนเลข 1
          params: { period_id: this.currentPeriodId } 
        });
        this.evaluationData = response.data;
        this.processEvaluationData();
      } catch (error) {
        console.error("Fetch Error:", error);
        if (error.response && error.response.status === 401) {
          alert('Session หมดอายุ กรุณา Login ใหม่');
          this.$router.push('/login');
        }
      } finally {
        this.loading = false; // ปิด Loading เมื่อทุกอย่างเสร็จสิ้น
      }
    },

    processEvaluationData() {
      this.evaluationData.forEach(topic => {
        topic.indicators.forEach(ind => {
          ind.tempFile = null;
          if (ind.allowed_evidence && ind.allowed_evidence.length === 1) {
            ind.selectedEvidenceType = ind.allowed_evidence[0].id;
          } else {
            ind.selectedEvidenceType = null;
          }
        });
      });
    },

    async handleFileUpload(indicator) {
      const file = Array.isArray(indicator.tempFile) ? indicator.tempFile[0] : indicator.tempFile;
      if (!file) return;

      if (!indicator.selectedEvidenceType) {
        alert('กรุณาเลือกประเภทเอกสารก่อน');
        indicator.tempFile = null;
        return;
      }

      this.uploadingId = indicator.id;

      const formData = new FormData();
      formData.append('file', file);
      // ✅ แก้ตรงนี้: ใช้ตัวแปร currentPeriodId แทน this.currentUser.id (ที่ใส่ผิดช่อง) หรือเลข 1
      formData.append('period_id', this.currentPeriodId); 
      formData.append('evaluatee_id', this.currentUser.id);
      formData.append('indicator_id', indicator.id);
      formData.append('evidence_type_id', indicator.selectedEvidenceType);

      try {
        const res = await axios.post('http://localhost:7000/api/upload/file', formData, {
          headers: {
            'Content-Type': 'multipart/form-data',
            'Authorization': `Bearer ${this.token}`
          }
        });
        console.log("Response from upload:", res.data);
        if (!indicator.uploaded_files) indicator.uploaded_files = [];
        indicator.uploaded_files.push({
         id: res.data.attachment_id || res.data.id || res.data.insertId,
          file_name: file.name
        });
        indicator.tempFile = null;

      } catch (error) {
        alert('อัปโหลดล้มเหลว: ' + (error.response?.data?.message || error.message));
        indicator.tempFile = null;
      } finally {
        this.uploadingId = null;
      }
    },

    async deleteFile(fileId, indicator) {
      if (!confirm('ต้องการลบไฟล์นี้ใช่ไหม?')) return;

      try {
        await axios.delete(`http://localhost:7000/api/upload/file/${fileId}`, {
          headers: { Authorization: `Bearer ${this.token}` }
        });
        indicator.uploaded_files = indicator.uploaded_files.filter(f => f.id !== fileId);
      } catch (error) {
        console.error("Delete Error:", error);
        alert('ลบไฟล์ไม่สำเร็จ: ' + (error.response?.data?.message || error.message));
      }
    }
  }
};
definePageMeta({
  middleware: 'auth'
})
</script>