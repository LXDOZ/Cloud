<template>
  <q-page padding>
    <div class="text-h4 q-mb-md">Version Control + Docker Demo (Quasar)</div>

    <q-card class="q-mb-md">
      <q-card-section>
        <div class="text-h6">Git Workflow (ตัวอย่างขั้นตอนทำงาน)</div>
        <q-list bordered separator class="q-mt-sm">
          <q-item v-for="(step, index) in gitSteps" :key="index">
            <q-item-section avatar>
              <q-badge>{{ index + 1 }}</q-badge>
            </q-item-section>
            <q-item-section>
              <q-item-label>{{ step.title }}</q-item-label>
              <q-item-label caption>{{ step.detail }}</q-item-label>
            </q-item-section>
          </q-item>
        </q-list>
      </q-card-section>
    </q-card>

    <q-card class="q-mb-md">
      <q-card-section>
        <div class="text-h6">Docker Concepts (สรุปสั้น ๆ)</div>
        <q-list bordered separator class="q-mt-sm">
          <q-item v-for="item in dockerItems" :key="item.title">
            <q-item-section>
              <q-item-label>{{ item.title }}</q-item-label>
              <q-item-label caption>{{ item.detail }}</q-item-label>
            </q-item-section>
          </q-item>
        </q-list>
      </q-card-section>
    </q-card>

    <q-card>
      <q-card-section>
        <div class="text-h6">Docker Quick Reference</div>
        <q-list bordered separator class="q-mt-sm">
          <q-item v-for="command in dockerCommands" :key="command.command">
            <q-item-section>
              <q-item-label>
                <code>{{ command.command }}</code>
              </q-item-label>
              <q-item-label caption>{{ command.detail }}</q-item-label>
            </q-item-section>
          </q-item>
        </q-list>
      </q-card-section>
    </q-card>

    <q-card class="q-mt-md">
      <q-card-section>
        <div class="text-h6">ข้อมูลจาก Express API</div>

        <q-spinner v-if="loading" color="primary" size="2em" aria-label="กำลังโหลด" />
        <q-banner v-else-if="apiError" class="bg-red-1 text-red-9" role="alert">
          {{ apiError }}
        </q-banner>
        <q-list v-else-if="apiData" bordered separator class="q-mt-sm">
          <q-item v-for="(item, key) in apiData" :key="key">
            <q-item-section>
              <q-item-label>{{ item.title }}</q-item-label>
              <q-item-label caption>{{ item.detail }}</q-item-label>
              <q-item-label v-if="item.fullName" caption>
                ชื่อ-นามสกุล: {{ item.fullName }}
              </q-item-label>
              <q-item-label v-if="item.studentId" caption>
                รหัสนักศึกษา: {{ item.studentId }}
              </q-item-label>
            </q-item-section>
          </q-item>
        </q-list>

        <q-btn
          class="q-mt-md"
          color="primary"
          label="โหลดข้อมูลใหม่"
          :disable="loading"
          @click="fetchData"
        />
      </q-card-section>
    </q-card>
  </q-page>
</template>

<script setup>
import axios from 'axios'
import { onMounted, ref } from 'vue'

const gitSteps = [
  {
    title: 'แก้โค้ด Quasar ใน src/',
    detail: 'เพิ่มหน้าหรือ component ใหม่ เช่น src/pages/IndexPage.vue',
  },
  {
    title: 'ตรวจสอบสถานะไฟล์',
    detail: 'ใช้ git status เพื่อดูว่าไฟล์ใดถูกแก้ไข',
  },
  {
    title: 'เพิ่มไฟล์เข้า staging',
    detail: 'ใช้ git add frontend/src/pages/IndexPage.vue',
  },
  {
    title: 'สร้าง commit',
    detail: 'เช่น feat: add Git and Docker demo page',
  },
  {
    title: 'push และเปิด Pull Request',
    detail: 'ใช้ git push origin feature/quasar-demo จากนั้นเปิด PR ไป main',
  },
]

const dockerItems = [
  {
    title: 'Image',
    detail: 'แม่พิมพ์ที่รวมซอร์สและการตั้งค่าเพื่อสร้าง container',
  },
  {
    title: 'Container',
    detail: 'อินสแตนซ์ที่กำลังรันจาก image',
  },
  {
    title: 'Volume',
    detail: 'เก็บข้อมูลถาวรแยกออกจากวงจรชีวิตของ container',
  },
  {
    title: 'Network',
    detail: 'เชื่อมบริการใน Docker เช่น frontend กับ backend',
  },
]

const dockerCommands = [
  {
    command: 'docker build -t my-quasar-frontend:latest -f frontend/Dockerfile ./frontend',
    detail: 'สร้าง Docker image ของ Quasar frontend',
  },
  {
    command:
      'docker run -d -p 8080:80 --name my-quasar-frontend-container my-quasar-frontend:latest',
    detail: 'รัน container และเปิดเข้าที่ localhost:8080',
  },
  {
    command: 'docker ps',
    detail: 'ตรวจสอบ container ที่กำลังทำงาน',
  },
  {
    command: 'docker stop my-quasar-frontend-container',
    detail: 'หยุด container ที่กำลังทำงาน ก่อนลบหรือสร้าง container ชื่อเดิมใหม่',
  },
  {
    command: 'docker rm my-quasar-frontend-container',
    detail: 'ลบ container ที่หยุดแล้ว เพื่อคืนชื่อให้ใช้งานใหม่',
  },
  {
    command: 'docker compose up -d --build',
    detail: 'สร้างและรันบริการ frontend จาก docker-compose.yml',
  },
  {
    command: 'docker compose logs frontend',
    detail: 'ดู log ของบริการ frontend เพื่อตรวจสอบการทำงานหรือข้อผิดพลาด',
  },
  {
    command: 'docker compose down',
    detail: 'หยุดและลบ container และ network ที่ Compose สร้าง',
  },
]

const apiData = ref(null)
const loading = ref(false)
const apiError = ref('')

async function fetchData() {
  loading.value = true
  apiError.value = ''

  try {
    const { data } = await axios.get('/api/demo', { timeout: 5000 })
    apiData.value = data
  } catch {
    apiError.value = 'โหลดข้อมูลจาก Express API ไม่สำเร็จ ลองกดโหลดข้อมูลใหม่'
  } finally {
    loading.value = false
  }
}

onMounted(fetchData)
</script>
