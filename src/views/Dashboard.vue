<template>
  <div class="dashboard-container">
    <!-- HEADER -->
    <v-card elevation="0" class="header-card rounded-0">
      <div class="pa-6">
        <div class="d-flex align-center">
          <v-icon size="36" color="black" class="mr-4">mdi-shield-account</v-icon>
          <div>
            <h1 class="text-h4 font-weight-light mb-1 text-black">EigenSecure Dashboard</h1>
            <p class="text-body-1 text-black mb-0">Comprehensive security overview and system analytics</p>
          </div>
          <v-spacer></v-spacer>
          <v-chip variant="flat" color="#0078D4" class="text-black">
            <v-icon start icon="mdi-circle" size="12" color="success"></v-icon>
            Live System
          </v-chip>
        </div>
      </div>
    </v-card>

    <!-- CONTENT -->
    <div class="content-wrapper pa-6">

      <!-- QUICK ACTION BAR -->
      <v-card elevation="1" class="quick-actions-bar rounded-lg pa-4 mb-6">
        <div class="d-flex align-center justify-space-between">
          <div class="text-h6 font-weight-medium">Quick Actions</div>
          <div class="d-flex gap-2">
            <v-btn color="primary" variant="flat" size="small">
              <v-icon start>mdi-plus</v-icon>
              New Scan
            </v-btn>
            <v-btn color="primary" variant="outlined" size="small">
              <v-icon start>mdi-download</v-icon>
              Export Report
            </v-btn>
            <v-btn color="primary" variant="outlined" size="small">
              <v-icon start>mdi-cog</v-icon>
              Settings
            </v-btn>
          </div>
        </div>
      </v-card>

      <!-- SECTION 1: KEY METRICS GRID -->
      <v-row dense class="mb-6">
        <v-col cols="12" sm="6" md="3" v-for="m in metrics" :key="m.title">
          <v-card elevation="1" class="rounded-lg pa-4 metric-card">
            <div class="d-flex align-center justify-space-between">
              <div>
                <div class="text-h5 font-weight-bold metric-value">{{ m.value }}</div>
                <div class="text-body-2 metric-label mt-1">{{ m.title }}</div>
                <div class="d-flex align-center mt-2">
                  <v-icon :color="m.trendColor" size="16" class="mr-1">
                    {{ m.trendIcon }}
                  </v-icon>
                  <span class="text-caption" :class="m.trendColor + '--text'">{{ m.trend }}</span>
                </div>
              </div>
              <v-avatar size="48" :color="m.color" class="metric-avatar">
                <v-icon size="24" color="white">{{ m.icon }}</v-icon>
              </v-avatar>
            </div>
          </v-card>
        </v-col>
      </v-row>

      <!-- SECTION 2: SECURITY OVERVIEW + THREAT FEED -->
      <v-row dense class="mb-6">
        <!-- SECURITY HEALTH -->
        <v-col cols="12" md="4">
          <v-card elevation="1" class="rounded-lg pa-4 security-card">
            <div class="d-flex align-center mb-3">
              <v-icon size="24" color="primary" class="mr-2">mdi-security</v-icon>
              <div class="text-h6 font-weight-medium">Security Health</div>
            </div>
            
            <div class="text-center mb-4">
              <div class="text-h3 font-weight-bold primary--text mb-2">87%</div>
              <v-progress-linear 
                rounded 
                height="8" 
                :model-value="87" 
                color="primary"
                class="mb-2"
              ></v-progress-linear>
              <div class="text-caption text-medium-emphasis">Optimal security level</div>
            </div>

            <v-divider class="my-3" />

            <v-list density="compact" class="py-0">
              <v-list-item v-for="item in securityItems" :key="item.text" class="px-0">
                <template #prepend>
                  <v-icon :color="item.statusColor" size="20">{{ item.icon }}</v-icon>
                </template>
                <v-list-item-title class="text-body-2">{{ item.text }}</v-list-item-title>
                <template #append>
                  <v-chip :color="item.statusColor" variant="flat" size="x-small">
                    {{ item.status }}
                  </v-chip>
                </template>
              </v-list-item>
            </v-list>
          </v-card>
        </v-col>

        <!-- THREAT INTELLIGENCE FEED -->
        <v-col cols="12" md="8">
          <v-card elevation="1" class="rounded-lg pa-4 threat-card" height="100%">
            <div class="d-flex align-center justify-space-between mb-3">
              <div class="d-flex align-center">
                <v-icon size="24" color="primary" class="mr-2">mdi-alert</v-icon>
                <div class="text-h6 font-weight-medium">Threat Intelligence Feed</div>
              </div>
              <v-chip color="error" variant="flat" size="small">
                <v-icon start size="16">mdi-circle</v-icon>
                3 Active Threats
              </v-chip>
            </div>

            <v-list density="comfortable" class="py-0">
              <v-list-item 
                v-for="threat in threatFeed" 
                :key="threat.id"
                class="threat-item"
              >
                <template #prepend>
                  <v-avatar size="40" :color="threat.severityColor">
                    <v-icon size="20" color="white">{{ threat.icon }}</v-icon>
                  </v-avatar>
                </template>
                
                <v-list-item-title class="text-body-1 font-weight-medium">
                  {{ threat.title }}
                </v-list-item-title>
                <v-list-item-subtitle class="text-caption">
                  {{ threat.description }}
                </v-list-item-subtitle>
                
                <template #append>
                  <div class="text-right">
                    <div class="text-caption text-medium-emphasis">{{ threat.time }}</div>
                    <v-chip :color="threat.severityColor" variant="flat" size="x-small">
                      {{ threat.severity }}
                    </v-chip>
                  </div>
                </template>
              </v-list-item>
            </v-list>
          </v-card>
        </v-col>
      </v-row>

      <!-- SECTION 3: SYSTEM PERFORMANCE + ACTIVITY -->
      <v-row dense class="mb-6">
        <!-- SYSTEM PERFORMANCE -->
        <v-col cols="12" md="8">
          <v-card elevation="1" class="rounded-lg pa-4 performance-card">
            <div class="d-flex align-center mb-3">
              <v-icon size="24" color="primary" class="mr-2">mdi-monitor-dashboard</v-icon>
              <div class="text-h6 font-weight-medium">System Performance</div>
            </div>

            <v-row dense>
              <v-col cols="6" sm="3" v-for="stat in performanceStats" :key="stat.title">
                <v-card variant="flat" class="text-center pa-3 stat-card">
                  <v-icon :color="stat.color" size="28" class="mb-2">{{ stat.icon }}</v-icon>
                  <div class="text-h6 font-weight-bold">{{ stat.value }}</div>
                  <div class="text-caption text-medium-emphasis">{{ stat.title }}</div>
                </v-card>
              </v-col>
            </v-row>

            <v-divider class="my-4" />

            <!-- PERFORMANCE CHARTS PLACEHOLDER -->
            <div class="charts-placeholder">
              <div class="d-flex justify-space-between align-center mb-2">
                <div class="text-body-1 font-weight-medium">Resource Usage</div>
                <v-chip variant="outlined" size="small">Last 24h</v-chip>
              </div>
              <div class="chart-grid">
                <div class="chart-item">
                  <div class="chart-bar" style="height: 60%"></div>
                  <div class="text-caption mt-1">CPU</div>
                </div>
                <div class="chart-item">
                  <div class="chart-bar" style="height: 45%"></div>
                  <div class="text-caption mt-1">Memory</div>
                </div>
                <div class="chart-item">
                  <div class="chart-bar" style="height: 75%"></div>
                  <div class="text-caption mt-1">Network</div>
                </div>
                <div class="chart-item">
                  <div class="chart-bar" style="height: 30%"></div>
                  <div class="text-caption mt-1">Storage</div>
                </div>
              </div>
            </div>
          </v-card>
        </v-col>

        <!-- RECENT ACTIVITY -->
        <v-col cols="12" md="4">
          <v-card elevation="1" class="rounded-lg pa-4 activity-card" height="100%">
            <div class="d-flex align-center mb-3">
              <v-icon size="24" color="primary" class="mr-2">mdi-history</v-icon>
              <div class="text-h6 font-weight-medium">Recent Activity</div>
            </div>

            <v-timeline density="compact" align="start" class="px-0">
              <v-timeline-item
                v-for="activity in recentActivity"
                :key="activity.id"
                :dot-color="activity.color"
                size="small"
              >
                <div class="d-flex justify-space-between align-start">
                  <div>
                    <div class="text-body-2 font-weight-medium">{{ activity.title }}</div>
                    <div class="text-caption text-medium-emphasis">{{ activity.description }}</div>
                  </div>
                  <div class="text-caption text-medium-emphasis text-right">{{ activity.time }}</div>
                </div>
              </v-timeline-item>
            </v-timeline>
          </v-card>
        </v-col>
      </v-row>

      <!-- SECTION 4: SECURITY INSIGHTS + COMPLIANCE -->
      <v-row dense>
        <!-- SECURITY INSIGHTS -->
        <v-col cols="12" md="6">
          <v-card elevation="1" class="rounded-lg pa-4 insights-card">
            <div class="d-flex align-center mb-3">
              <v-icon size="24" color="primary" class="mr-2">mdi-lightbulb</v-icon>
              <div class="text-h6 font-weight-medium">Security Insights</div>
            </div>

            <v-row dense>
              <v-col cols="6" v-for="insight in securityInsights" :key="insight.title">
                <v-card variant="flat" class="pa-3 insight-item text-center">
                  <v-icon :color="insight.color" size="32" class="mb-2">{{ insight.icon }}</v-icon>
                  <div class="text-h6 font-weight-bold">{{ insight.value }}</div>
                  <div class="text-body-2 font-weight-medium">{{ insight.title }}</div>
                  <div class="text-caption text-medium-emphasis mt-1">{{ insight.description }}</div>
                </v-card>
              </v-col>
            </v-row>
          </v-card>
        </v-col>

        <!-- COMPLIANCE STATUS -->
        <v-col cols="12" md="6">
          <v-card elevation="1" class="rounded-lg pa-4 compliance-card">
            <div class="d-flex align-center mb-3">
              <v-icon size="24" color="primary" class="mr-2">mdi-file-document-check</v-icon>
              <div class="text-h6 font-weight-medium">Compliance Status</div>
            </div>

            <v-list density="compact" class="py-0">
              <v-list-item 
                v-for="compliance in complianceStatus" 
                :key="compliance.standard"
                class="px-0"
              >
                <template #prepend>
                  <v-icon :color="compliance.statusColor" size="20">
                    {{ compliance.statusIcon }}
                  </v-icon>
                </template>
                
                <v-list-item-title class="text-body-2 font-weight-medium">
                  {{ compliance.standard }}
                </v-list-item-title>
                
                <template #append>
                  <div class="text-right">
                    <div class="text-caption font-weight-medium" :class="compliance.statusColor + '--text'">
                      {{ compliance.status }}
                    </div>
                    <div class="text-caption text-medium-emphasis">
                      {{ compliance.lastCheck }}
                    </div>
                  </div>
                </template>
              </v-list-item>
            </v-list>

            <v-divider class="my-3" />

            <div class="text-center">
              <v-progress-circular
                :model-value="85"
                :size="80"
                :width="8"
                color="primary"
              >
                <span class="text-caption font-weight-bold">85%</span>
              </v-progress-circular>
              <div class="text-caption text-medium-emphasis mt-2">Overall Compliance Score</div>
            </div>
          </v-card>
        </v-col>
      </v-row>

    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// Enhanced metrics with more data
const metrics = ref([
  { 
    title: "Protected Assets", 
    value: "2.5K", 
    icon: "mdi-shield-check", 
    color: "primary",
    trend: "+12% this month",
    trendIcon: "mdi-trending-up",
    trendColor: "success"
  },
  { 
    title: "Active Threats", 
    value: "8", 
    icon: "mdi-alert", 
    color: "error",
    trend: "3 new today",
    trendIcon: "mdi-alert-circle",
    trendColor: "error"
  },
  { 
    title: "Security Score", 
    value: "94%", 
    icon: "mdi-chart-line", 
    color: "success",
    trend: "+2% improved",
    trendIcon: "mdi-trending-up",
    trendColor: "success"
  },
  { 
    title: "Incidents", 
    value: "12", 
    icon: "mdi-bug", 
    color: "warning",
    trend: "4 resolved",
    trendIcon: "mdi-trending-down",
    trendColor: "success"
  }
])

// Security health items
const securityItems = [
  { text: "Endpoint Protection", icon: "mdi-laptop", status: "Active", statusColor: "success" },
  { text: "Network Security", icon: "mdi-lan", status: "Active", statusColor: "success" },
  { text: "Data Encryption", icon: "mdi-key", status: "Enabled", statusColor: "success" },
  { text: "Threat Detection", icon: "mdi-radar", status: "Scanning", statusColor: "info" }
]

// Threat intelligence feed
const threatFeed = [
  {
    id: 1,
    title: "Suspicious Login Attempt",
    description: "Multiple failed login attempts from unknown IP",
    time: "10:23 AM",
    severity: "High",
    severityColor: "error",
    icon: "mdi-login"
  },
  {
    id: 2,
    title: "Malware Detection",
    description: "Potential malware signature detected",
    time: "09:45 AM",
    severity: "Critical",
    severityColor: "error",
    icon: "mdi-virus"
  },
  {
    id: 3,
    title: "Data Export Alert",
    description: "Large data export detected",
    time: "Yesterday",
    severity: "Medium",
    severityColor: "warning",
    icon: "mdi-download"
  },
  {
    id: 4,
    title: "System Update",
    description: "Security patches applied successfully",
    time: "Yesterday",
    severity: "Info",
    severityColor: "info",
    icon: "mdi-update"
  }
]

// Performance statistics
const performanceStats = [
  { title: "CPU Usage", value: "42%", icon: "mdi-cpu-64-bit", color: "primary" },
  { title: "Memory", value: "68%", icon: "mdi-memory", color: "info" },
  { title: "Network", value: "1.2Gbps", icon: "mdi-speedometer", color: "success" },
  { title: "Storage", value: "45%", icon: "mdi-harddisk", color: "warning" }
]

// Recent activity timeline
const recentActivity = [
  {
    id: 1,
    title: "User Login",
    description: "Admin user logged in from new device",
    time: "11:30 AM",
    color: "success"
  },
  {
    id: 2,
    title: "Security Scan",
    description: "Completed full system security scan",
    time: "10:15 AM",
    color: "info"
  },
  {
    id: 3,
    title: "Policy Update",
    description: "Updated security policies",
    time: "09:45 AM",
    color: "warning"
  },
  {
    id: 4,
    title: "Backup Completed",
    description: "System backup completed successfully",
    time: "06:00 AM",
    color: "success"
  }
]

// Security insights
const securityInsights = [
  {
    title: "Vulnerabilities",
    value: "24",
    description: "Need attention",
    icon: "mdi-shield-alert",
    color: "warning"
  },
  {
    title: "Patches Applied",
    value: "156",
    description: "This month",
    icon: "mdi-package-up",
    color: "success"
  },
  {
    title: "Threats Blocked",
    value: "1.2K",
    description: "Last 24h",
    icon: "mdi-shield-check",
    color: "primary"
  },
  {
    title: "Compliance",
    value: "98%",
    description: "Standards met",
    icon: "mdi-certificate",
    color: "info"
  }
]

// Compliance status
const complianceStatus = [
  {
    standard: "ISO 27001",
    status: "Compliant",
    statusColor: "success",
    statusIcon: "mdi-check-circle",
    lastCheck: "2 days ago"
  },
  {
    standard: "SOC 2",
    status: "In Review",
    statusColor: "warning",
    statusIcon: "mdi-clock",
    lastCheck: "1 week ago"
  },
  {
    standard: "GDPR",
    status: "Compliant",
    statusColor: "success",
    statusIcon: "mdi-check-circle",
    lastCheck: "1 month ago"
  },
  {
    standard: "HIPAA",
    status: "Needs Audit",
    statusColor: "error",
    statusIcon: "mdi-alert",
    lastCheck: "3 months ago"
  }
]
</script>

<style scoped>
.dashboard-container {
  background-color: #f8f9fa;
  min-height: 100vh;
}

.header-card {
  background: linear-gradient(135deg, #ffffff 0%, #ffffff 100%) !important;
  border-bottom: 1px solid #e0e0e0;
}
.header-card .text-white {
  color: rgb(0, 0, 0) !important;
}

.content-wrapper {
  max-width: 1600px;
  margin: 0 auto;
}

/* Quick Actions Bar */
.quick-actions-bar {
  background: white;
  border: 1px solid #e0e0e0;
}

/* Card Styles */
.metric-card, .security-card, .threat-card, .performance-card, 
.activity-card, .insights-card, .compliance-card {
  background: white;
  border: 1px solid #e0e0e0;
  transition: all 0.3s ease;
  height: 100%;
}

.metric-card:hover, .security-card:hover, .threat-card:hover,
.performance-card:hover, .activity-card:hover, .insights-card:hover,
.compliance-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1) !important;
}

/* Metric Cards */
.metric-avatar {
  background: linear-gradient(135deg, #0078d4, #00bcf2);
}

.metric-value {
  color: #1a1a1a;
}

.metric-label {
  color: #666;
}

/* Threat Items */
.threat-item {
  border-bottom: 1px solid #f0f0f0;
  padding: 12px 0;
}

.threat-item:last-child {
  border-bottom: none;
}

/* Performance Charts */
.charts-placeholder {
  background: #f8f9fa;
  border-radius: 8px;
  padding: 16px;
}

.chart-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16px;
  height: 120px;
}

.chart-item {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.chart-bar {
  width: 20px;
  background: linear-gradient(to top, #0078d4, #00bcf2);
  border-radius: 4px 4px 0 0;
  min-height: 20px;
}

/* Stat Cards */
.stat-card {
  background: #f8f9fa;
  border-radius: 8px;
  transition: all 0.3s ease;
}

.stat-card:hover {
  background: #e3f2fd;
  transform: translateY(-1px);
}

/* Insight Items */
.insight-item {
  background: #f8f9fa;
  border-radius: 8px;
  transition: all 0.3s ease;
}

.insight-item:hover {
  background: #e3f2fd;
  transform: translateY(-1px);
}

/* Custom timeline adjustments */
:deep(.v-timeline-item__body) {
  padding-bottom: 16px;
}

:deep(.v-timeline::before) {
  background-color: #e0e0e0;
}

:deep(.v-timeline-item__dot) {
  box-shadow: 0 0 0 4px white;
}

/* Progress bars */
:deep(.v-progress-linear__background) {
  background: #e0e0e0;
}

:deep(.v-progress-linear__determinate) {
  background: #0078d4;
}

/* Ensure proper spacing */
.gap-2 {
  gap: 8px;
}

/* Responsive adjustments */
@media (max-width: 960px) {
  .chart-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .content-wrapper {
    padding: 16px;
  }
}
</style>