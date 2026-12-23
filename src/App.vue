<script setup>
import { computed, onMounted, ref } from 'vue'
import Chart from 'chart.js/auto'

const activeMenu = ref('Ringkasan')
const period = ref('7 hari terakhir')
const search = ref('')
const menu = [
  { label: 'Ringkasan', icon: 'bi-grid-1x2-fill' },
  { label: 'Peta & Sebaran', icon: 'bi-map' },
  { label: 'Katalog Data', icon: 'bi-database' },
  { label: 'Layanan Peta', icon: 'bi-layers' },
  { label: 'Pengguna', icon: 'bi-people' },
  { label: 'Log Aktivitas', icon: 'bi-clock-history' }
]

const services = ref([
  { name: 'Administrasi Wilayah', type: 'MapServer', endpoint: '/arcgis/rest/services/Administrasi/MapServer', status: 'Online', latency: '82 ms' },
  { name: 'Citra Satelit Nasional', type: 'ImageServer', endpoint: '/arcgis/rest/services/Citra/ImageServer', status: 'Online', latency: '146 ms' },
  { name: 'Jaringan Jalan', type: 'FeatureServer', endpoint: '/arcgis/rest/services/Transportasi/FeatureServer', status: 'Online', latency: '98 ms' },
  { name: 'DEM Nasional', type: 'ImageServer', endpoint: '/arcgis/rest/services/DEM/ImageServer', status: 'Gangguan', latency: '—' }
])
const filteredServices = computed(() => services.value.filter(s =>
  `${s.name} ${s.type} ${s.endpoint}`.toLowerCase().includes(search.value.toLowerCase())
))
const activities = [
  { title: 'Data batas administrasi diperbarui', detail: 'Administrator • 09:32 WIB', icon: 'bi-arrow-repeat', color: 'blue' },
  { title: 'Layanan Citra Satelit diakses', detail: 'Public user • 09:18 WIB', icon: 'bi-image', color: 'green' },
  { title: 'Metadata dataset ditambahkan', detail: 'Operator • 08:54 WIB', icon: 'bi-file-earmark-plus', color: 'purple' },
  { title: 'Pengguna baru terdaftar', detail: 'Sistem • 08:21 WIB', icon: 'bi-person-plus', color: 'orange' }
]

let trafficChart
let categoryChart
onMounted(() => {
  const traffic = document.getElementById('trafficChart')
  trafficChart = new Chart(traffic, {
    type: 'line',
    data: {
      labels: ['Sen', 'Sel', 'Rab', 'Kam', 'Jum', 'Sab', 'Min'],
      datasets: [{
        label: 'Permintaan',
        data: [1250, 1780, 1520, 2240, 1980, 2680, 2410],
        borderColor: '#2375d8',
        backgroundColor: 'rgba(35,117,216,.10)',
        fill: true,
        tension: .38,
        borderWidth: 2.5,
        pointRadius: 3,
        pointBackgroundColor: '#2375d8'
      }]
    },
    options: {
      responsive: true, maintainAspectRatio: false,
      plugins: { legend: { display: false } },
      scales: {
        x: { grid: { display: false }, ticks: { color: '#8995a5' } },
        y: { beginAtZero: true, grid: { color: '#edf1f5' }, ticks: { color: '#8995a5' } }
      }
    }
  })
  categoryChart = new Chart(document.getElementById('categoryChart'), {
    type: 'doughnut',
    data: {
      labels: ['Administrasi', 'Lingkungan', 'Transportasi', 'Topografi', 'Lainnya'],
      datasets: [{ data: [32, 24, 19, 15, 10], backgroundColor: ['#2375d8', '#21a179', '#f0ad4e', '#8065d8', '#b8c3d1'], borderWidth: 0, hoverOffset: 5 }]
    },
    options: { responsive: true, maintainAspectRatio: false, cutout: '70%', plugins: { legend: { display: false } } }
  })
})
</script>

<template>
  <div class="app-shell">
    <aside class="sidebar">
      <div class="brand">
        <div class="brand-mark"><i class="bi bi-globe-asia-australia"></i></div>
        <div><div class="brand-name">GEO<span>PORTAL</span></div><div class="brand-sub">INFORMATION SYSTEM</div></div>
      </div>
      <div class="workspace-label">WORKSPACE</div>
      <nav class="nav flex-column sidebar-nav">
        <button v-for="item in menu" :key="item.label" class="nav-link" :class="{ active: activeMenu === item.label }" @click="activeMenu = item.label">
          <i class="bi" :class="item.icon"></i><span>{{ item.label }}</span>
          <i v-if="item.label === 'Layanan Peta'" class="bi bi-chevron-right ms-auto small"></i>
        </button>
      </nav>
      <div class="sidebar-bottom">
        <div class="help-card">
          <div class="help-icon"><i class="bi bi-headset"></i></div>
          <div class="help-title">Butuh bantuan?</div>
          <p>Hubungi administrator Geoportal untuk dukungan teknis.</p>
          <a href="mailto:admin@geoportal.go.id">Hubungi admin <i class="bi bi-arrow-up-right"></i></a>
        </div>
        <div class="user-profile">
          <div class="avatar">AD</div>
          <div class="user-meta"><strong>Administrator</strong><span>Super Admin</span></div>
          <button class="icon-button ms-auto" title="Menu akun"><i class="bi bi-three-dots"></i></button>
        </div>
      </div>
    </aside>

    <main class="main-content">
      <header class="topbar">
        <div class="breadcrumb-line"><span>Geoportal</span><i class="bi bi-chevron-right"></i><strong>{{ activeMenu }}</strong></div>
        <div class="top-actions">
          <span class="system-status"><span class="pulse"></span> Sistem operasional</span>
          <button class="icon-button notification" title="Notifikasi"><i class="bi bi-bell"></i><span></span></button>
          <div class="top-avatar">AD</div>
        </div>
      </header>

      <div class="page-wrap">
        <section class="welcome-row">
          <div>
            <div class="eyebrow">RABU, 23 DESEMBER 2026</div>
            <h1>{{ activeMenu === 'Ringkasan' ? 'Dashboard Geoportal' : activeMenu }}</h1>
            <p class="page-desc">Pantau performa, layanan, dan pemanfaatan data geospasial dalam satu tampilan.</p>
          </div>
          <button class="btn btn-primary refresh-btn" @click="$event.currentTarget.blur()"><i class="bi bi-arrow-clockwise me-2"></i>Refresh data</button>
        </section>

        <section class="row g-3 metric-row">
          <div class="col-12 col-sm-6 col-xl-3">
            <div class="metric-card">
              <div class="metric-top"><span>Total Dataset</span><div class="metric-icon blue-soft"><i class="bi bi-database"></i></div></div>
              <div class="metric-value">1.284</div><div class="metric-foot"><span class="trend positive"><i class="bi bi-arrow-up-right"></i> 8,4%</span><span> dibanding bulan lalu</span></div>
            </div>
          </div>
          <div class="col-12 col-sm-6 col-xl-3">
            <div class="metric-card">
              <div class="metric-top"><span>Layanan Aktif</span><div class="metric-icon green-soft"><i class="bi bi-layers"></i></div></div>
              <div class="metric-value">48 <small>/ 50</small></div><div class="metric-foot"><span class="trend positive"><i class="bi bi-check-circle"></i> 96%</span><span> tingkat ketersediaan</span></div>
            </div>
          </div>
          <div class="col-12 col-sm-6 col-xl-3">
            <div class="metric-card">
              <div class="metric-top"><span>Total Pengguna</span><div class="metric-icon purple-soft"><i class="bi bi-people"></i></div></div>
              <div class="metric-value">8.642</div><div class="metric-foot"><span class="trend positive"><i class="bi bi-arrow-up-right"></i> 12,6%</span><span> dibanding bulan lalu</span></div>
            </div>
          </div>
          <div class="col-12 col-sm-6 col-xl-3">
            <div class="metric-card">
              <div class="metric-top"><span>Permintaan Layanan</span><div class="metric-icon orange-soft"><i class="bi bi-activity"></i></div></div>
              <div class="metric-value">18.429</div><div class="metric-foot"><span class="trend positive"><i class="bi bi-arrow-up-right"></i> 5,2%</span><span> 7 hari terakhir</span></div>
            </div>
          </div>
        </section>

        <section class="row g-3 content-row">
          <div class="col-12 col-xl-8">
            <div class="panel-card chart-panel">
              <div class="panel-heading">
                <div><h2>Aktivitas Geoportal</h2><p>Tren permintaan layanan peta</p></div>
                <select class="form-select form-select-sm period-select" v-model="period"><option>7 hari terakhir</option><option>30 hari terakhir</option><option>12 bulan terakhir</option></select>
              </div>
              <div class="chart-area"><canvas id="trafficChart"></canvas></div>
              <div class="chart-summary"><div><span class="summary-dot"></span>Permintaan layanan</div><strong>18.429 <small>requests</small></strong></div>
            </div>
          </div>
          <div class="col-12 col-xl-4">
            <div class="panel-card category-panel">
              <div class="panel-heading"><div><h2>Kategori Dataset</h2><p>Distribusi data terpublikasi</p></div><button class="more-btn"><i class="bi bi-three-dots"></i></button></div>
              <div class="donut-wrap"><div class="donut-chart"><canvas id="categoryChart"></canvas><div class="donut-center"><strong>1.284</strong><span>Dataset</span></div></div></div>
              <div class="legend-list">
                <div><span class="legend-name"><i class="legend-color" style="background:#2375d8"></i>Administrasi</span><strong>32%</strong></div>
                <div><span class="legend-name"><i class="legend-color" style="background:#21a179"></i>Lingkungan</span><strong>24%</strong></div>
                <div><span class="legend-name"><i class="legend-color" style="background:#f0ad4e"></i>Transportasi</span><strong>19%</strong></div>
                <div><span class="legend-name"><i class="legend-color" style="background:#8065d8"></i>Topografi</span><strong>15%</strong></div>
                <div><span class="legend-name"><i class="legend-color" style="background:#b8c3d1"></i>Lainnya</span><strong>10%</strong></div>
              </div>
            </div>
          </div>
        </section>

        <section class="row g-3 lower-row">
          <div class="col-12 col-xl-7">
            <div class="panel-card services-panel">
              <div class="panel-heading services-heading">
                <div><h2>Status Layanan Peta</h2><p>Ringkasan konektivitas service endpoint</p></div>
                <a href="#" class="view-all" @click.prevent="activeMenu = 'Layanan Peta'">Lihat semua <i class="bi bi-arrow-right"></i></a>
              </div>
              <div class="table-responsive">
                <table class="table align-middle service-table">
                  <thead><tr><th>NAMA LAYANAN</th><th>TIPE</th><th>STATUS</th><th>LATENSI</th></tr></thead>
                  <tbody>
                    <tr v-for="service in filteredServices" :key="service.name">
                      <td><div class="service-name">{{ service.name }}</div><div class="service-endpoint">{{ service.endpoint }}</div></td>
                      <td><span class="type-chip">{{ service.type }}</span></td>
                      <td><span class="status-chip" :class="service.status === 'Online' ? 'online' : 'warning'"><i class="bi bi-circle-fill"></i>{{ service.status }}</span></td>
                      <td class="latency">{{ service.latency }}</td>
                    </tr>
                    <tr v-if="!filteredServices.length"><td colspan="4" class="text-center py-4 text-secondary">Layanan tidak ditemukan.</td></tr>
                  </tbody>
                </table>
              </div>
              <div class="service-search"><i class="bi bi-search"></i><input v-model="search" placeholder="Cari layanan..." aria-label="Cari layanan"></div>
            </div>
          </div>
          <div class="col-12 col-xl-5">
            <div class="panel-card activity-panel">
              <div class="panel-heading"><div><h2>Aktivitas Terbaru</h2><p>Aktivitas pada sistem Geoportal</p></div><button class="more-btn"><i class="bi bi-three-dots"></i></button></div>
              <div class="activity-list">
                <div v-for="(activity, index) in activities" :key="activity.title" class="activity-item">
                  <div class="activity-icon" :class="activity.color"><i class="bi" :class="activity.icon"></i></div>
                  <div class="activity-copy"><strong>{{ activity.title }}</strong><span>{{ activity.detail }}</span></div>
                  <i v-if="index === 0" class="bi bi-dot activity-new"></i>
                </div>
              </div>
              <a href="#" class="activity-link" @click.prevent="activeMenu = 'Log Aktivitas'">Lihat seluruh aktivitas <i class="bi bi-arrow-right"></i></a>
            </div>
          </div>
        </section>
        <footer class="footer"><span>© 2026 Geoportal Dashboard</span><span>Geoportal Monitoring <i class="bi bi-globe2"></i></span></footer>
      </div>
    </main>
  </div>
</template>