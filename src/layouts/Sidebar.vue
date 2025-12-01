<template>
  <div class="sidebar-inner">
    <!-- HEADER SECTION -->
    <div class="sidebar-header">
      <div class="logo-section d-flex align-center pa-3">
        <v-avatar size="32" class="mr-3">
  <img :src="profileImg" alt="Admin Profile" />
</v-avatar>
        <span v-if="!isRail" class="logo-text">Welcome Admin!</span>
      </div>
    </div>

    <v-divider class="sidebar-divider" />

    <!-- CLEAN NAVIGATION MENU -->
    <div class="navigation-section">
      <v-list density="compact" nav class="sidebar-menu">
        
        <!-- Dashboard -->
        <v-list-item
          to="/"
          class="menu-item"
          active-class="menu-active"
          @click="closeAllSections"
        >
          <v-tooltip activator="parent" location="right" open-delay="100">
    Dashboard
  </v-tooltip>
          <template #prepend>
            <v-icon class="menu-icon" size="25">mdi-view-dashboard</v-icon>
          </template>
          <v-list-item-title v-if="!isRail" class="menu-text">Dashboard</v-list-item-title>
        </v-list-item>

        <!-- User Management Section -->
        <div class="menu-section">
          <v-list-item
            class="menu-header"
            @click="toggleSection('users')"
          >
            <v-tooltip activator="parent" location="right" open-delay="100">
    User Management
  </v-tooltip>
            <template #prepend>
              <v-icon class="menu-icon" size="25">mdi-account-group</v-icon>
            </template>
            <v-list-item-title v-if="!isRail" class="menu-text">User Management</v-list-item-title>
            <template #append v-if="!isRail">
              <v-icon class="chevron" :class="{ rotated: expandedSection === 'users' }">
                mdi-chevron-down
              </v-icon>
            </template>
          </v-list-item>

          <transition name="slide" v-if="!isRail">
            <div v-if="expandedSection === 'users'" class="submenu">
              <v-list-item
                v-for="item in userItems"
                :key="item.route"
                :to="item.route"
                class="submenu-item"
                active-class="submenu-active"
                @click="handleSubmenuClick"
              >
                <template #prepend>
                  <v-icon class="submenu-icon">{{ item.icon }}</v-icon>
                </template>
                <v-list-item-title class="submenu-text">{{ item.label }}</v-list-item-title>
              </v-list-item>
            </div>
          </transition>
        </div>

        <!-- Security Section -->
        <div class="menu-section">
          <v-list-item
            class="menu-header"
            @click="toggleSection('security')"
          >
            <v-tooltip activator="parent" location="right" open-delay="100">
    Security
  </v-tooltip>
            <template #prepend>
              <v-icon class="menu-icon" size="25">mdi-shield-account</v-icon>
            </template>
            <v-list-item-title v-if="!isRail" class="menu-text">Security</v-list-item-title>
            <template #append v-if="!isRail">
              <v-icon class="chevron" :class="{ rotated: expandedSection === 'security' }">
                mdi-chevron-down
              </v-icon>
            </template>
          </v-list-item>

          <transition name="slide" v-if="!isRail">
            <div v-if="expandedSection === 'security'" class="submenu">
              <v-list-item
                v-for="item in securityItems"
                :key="item.route"
                :to="item.route"
                class="submenu-item"
                active-class="submenu-active"
                @click="handleSubmenuClick"
              >
                <template #prepend>
                  <v-icon class="submenu-icon">{{ item.icon }}</v-icon>
                </template>
                <v-list-item-title class="submenu-text">{{ item.label }}</v-list-item-title>
              </v-list-item>
            </div>
          </transition>
        </div>

        <!-- Resources Section -->
        <div class="menu-section">
          <v-list-item
            class="menu-header"
            @click="toggleSection('resources')"
          >
            <v-tooltip activator="parent" location="right" open-delay="100">
    Resources
  </v-tooltip>
            <template #prepend>
              <v-icon class="menu-icon" size="25">mdi-folder</v-icon>
            </template>
            <v-list-item-title v-if="!isRail" class="menu-text">Resources</v-list-item-title>
            <template #append v-if="!isRail">
              <v-icon class="chevron" :class="{ rotated: expandedSection === 'resources' }">
                mdi-chevron-down
              </v-icon>
            </template>
          </v-list-item>

          <transition name="slide" v-if="!isRail">
            <div v-if="expandedSection === 'resources'" class="submenu">
              <v-list-item
                v-for="item in resourceItems"
                :key="item.route"
                :to="item.route"
                class="submenu-item"
                active-class="submenu-active"
                @click="handleSubmenuClick"
              >
                <template #prepend>
                  <v-icon class="submenu-icon">{{ item.icon }}</v-icon>
                </template>
                <v-list-item-title class="submenu-text">{{ item.label }}</v-list-item-title>
              </v-list-item>
            </div>
          </transition>
        </div>

        <!-- Analytics Section -->
        <div class="menu-section">
          <v-list-item
            class="menu-header"
            @click="toggleSection('analytics')"
          >
            <v-tooltip activator="parent" location="right" open-delay="100">
    Analytics
  </v-tooltip>
            <template #prepend>
              <v-icon class="menu-icon" size="25">mdi-chart-bar</v-icon>
            </template>
            <v-list-item-title v-if="!isRail" class="menu-text">Analytics</v-list-item-title>
            <template #append v-if="!isRail">
              <v-icon class="chevron" :class="{ rotated: expandedSection === 'analytics' }">
                mdi-chevron-down
              </v-icon>
            </template>
          </v-list-item>

          <transition name="slide" v-if="!isRail">
            <div v-if="expandedSection === 'analytics'" class="submenu">
              <v-list-item
                v-for="item in analyticsItems"
                :key="item.route"
                :to="item.route"
                class="submenu-item"
                active-class="submenu-active"
                @click="handleSubmenuClick"
              >
                <template #prepend>
                  <v-icon class="submenu-icon">{{ item.icon }}</v-icon>
                </template>
                <v-list-item-title class="submenu-text">{{ item.label }}</v-list-item-title>
              </v-list-item>
            </div>
          </transition>
        </div>

        <!-- Settings -->
        <v-list-item
          to="/settings"
          class="menu-item"
          active-class="menu-active"
          @click="closeAllSections"
        >
          <v-tooltip activator="parent" location="right" open-delay="100">
    Settings
  </v-tooltip>
          <template #prepend>
            <v-icon class="menu-icon" size="25">mdi-cog</v-icon>
          </template>
          <v-list-item-title v-if="!isRail" class="menu-text">Settings</v-list-item-title>
        </v-list-item>

      </v-list>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'
import { useRoute } from 'vue-router'
import profileImg from '../assets/Profile.png'


const route = useRoute()

// Props for rail mode
const props = defineProps({
  isRail: { type: Boolean, default: false }
})

// Only one section can be expanded at a time
const expandedSection = ref('')

// Menu items with icons
const userItems = [
  { label: 'All Users', route: '/users', icon: 'mdi-account-multiple' },
  { label: 'User Groups', route: '/groups', icon: 'mdi-account-group' },
  { label: 'Roles & Permissions', route: '/roles', icon: 'mdi-key-chain' },
  { label: 'Access Requests', route: '/access-requests', icon: 'mdi-account-clock' }
]

const securityItems = [
  { label: 'Security Policies', route: '/security/policies', icon: 'mdi-shield-check' },
  { label: 'Audit Logs', route: '/security/audit', icon: 'mdi-clipboard-text' },
  { label: 'Threat Detection', route: '/security/threats', icon: 'mdi-radar' },
  { label: 'Compliance', route: '/security/compliance', icon: 'mdi-file-document-check' }
]

const resourceItems = [
  { label: 'All Resources', route: '/resources', icon: 'mdi-folder-multiple' },
  { label: 'Shared Drives', route: '/resources/shared', icon: 'mdi-google-drive' },
  { label: 'Applications', route: '/resources/apps', icon: 'mdi-application' },
  { label: 'API Endpoints', route: '/resources/apis', icon: 'mdi-web' }
]

const analyticsItems = [
  { label: 'Usage Statistics', route: '/analytics/usage', icon: 'mdi-chart-line' },
  { label: 'Security Reports', route: '/analytics/security', icon: 'mdi-file-chart' },
  { label: 'Performance', route: '/analytics/performance', icon: 'mdi-speedometer' },
  { label: 'Custom Reports', route: '/analytics/custom', icon: 'mdi-chart-box' }
]

// Toggle section - only one can be open at a time
const toggleSection = (section) => {
  if (expandedSection.value === section) {
    expandedSection.value = ''
  } else {
    expandedSection.value = section
  }
}

// Close all sections
const closeAllSections = () => {
  expandedSection.value = ''
}

// Handle submenu clicks WITHOUT closing the parent
const handleSubmenuClick = () => {
  // Don't close the parent section when clicking submenu items
  // This prevents the flickering
  // Only navigate to the route
}

// Auto-expand sections based on current route (only when sidebar is open)
watch(() => route.path, (newPath) => {
  if (props.isRail) return // Don't auto-expand when in rail mode
  
  if (newPath.includes('/users') || newPath.includes('/groups') || newPath.includes('/roles')) {
    expandedSection.value = 'users'
  } else if (newPath.includes('/security')) {
    expandedSection.value = 'security'
  } else if (newPath.includes('/resources')) {
    expandedSection.value = 'resources'
  } else if (newPath.includes('/analytics')) {
    expandedSection.value = 'analytics'
  } else if (newPath === '/') {
    expandedSection.value = ''
  }
}, { immediate: true })

// Auto-close sections when sidebar collapses (rail mode)
watch(() => props.isRail, (newVal) => {
  if (newVal) {
    // Close all sections when sidebar collapses
    expandedSection.value = ''
  }
})
</script>

<style scoped>
/* Keep ALL your existing CSS styles exactly as they are */
/* I'm not changing any styles, only fixing the JavaScript logic */

.sidebar-inner {
  height: 100%;
  background: #ffffff;
  border-right: 1px solid #d2d0ce;
  display: flex;
  flex-direction: column;
}

/* Header Section - Azure Gradient */
.sidebar-header {
  background: linear-gradient(135deg, #ffffff 0%, #ffffff 100%);
}

.logo-section {
  min-height: 64px;
}

.logo-text {
  font-size: 16px;
  font-weight: 600;
  color: #000000;
  letter-spacing: 0.5px;
}

.sidebar-divider {
  margin: 0;
  border-color: rgba(255, 255, 255, 0.2);
}

/* Navigation Section */
.navigation-section {
  flex: 1;
  overflow-y: auto;
  padding: 5px 0;
  background: #ffffff;
}

.sidebar-menu {
  padding: 0 !important;
}

/* Menu Sections */
.menu-section {
  margin-bottom: 5px;
}

/* Main Menu Items */
.menu-item {
  border-radius: 0;
  margin: 0;
  min-height: 40px;
  padding: 15px;
  transition: background-color 0.2s ease;
  border: none;
}

.menu-item:hover {
  background: #f3f2f1;
}

.menu-active {
  background: #deecf9 !important;
  border-right: 3px solid #0078d4;
}

.menu-active .menu-icon {
  color: #0078d4 !important;
}

.menu-active .menu-text {
  color: #323130 !important;
  font-weight: 600;
}

/* Menu Headers */
.menu-header {
  border-radius: 0;
  margin: 0;
  min-height: 40px;
  padding: 15px;
  transition: background-color 0.2s ease;
  cursor: pointer;
  border: none;
}

.menu-header:hover {
  background: #f3f2f1;
}

.menu-header:hover .menu-icon {
  color: #0078d4 !important;
}

.menu-icon {
  color: #605e5c !important;
  margin-right: 8px;
  font-size: 18px;
  transition: color 0.2s ease;
}

.menu-text {
  font-size: 13px;
  font-weight: 500;
  color: #323130 !important;
}

.chevron {
  color: #605e5c;
  transition: transform 0.2s ease;
  font-size: 16px;
}

.chevron.rotated {
  transform: rotate(180deg);
  color: #0078d4;
}

/* Submenu with Slide Transition */
.submenu {
  background: #fafafa;
  border-left: 2px solid #deecf9;
  margin-left: 12px;
  overflow: hidden;
}

/* Slide Transition */
.slide-enter-active {
  transition: all 0.2s ease;
  max-height: 200px;
}

.slide-leave-active {
  transition: all 0.2s ease;
  max-height: 200px;
}

.slide-enter-from {
  opacity: 0;
  max-height: 0;
}

.slide-leave-to {
  opacity: 0;
  max-height: 0;
}

/* Submenu Items */
.submenu-item {
  border-radius: 0;
  margin: 0;
  min-height: 36px;
  padding: 0 12px 0 28px;
  transition: background-color 0.2s ease;
  border: none;
}

.submenu-item:hover {
  background: #f3f2f1;
}

.submenu-active {
  background: #0078d4 !important;
}

.submenu-active .submenu-icon {
  color: #ffffff !important;
}

.submenu-active .submenu-text {
  color: #ffffff !important;
  font-weight: 500;
}

.submenu-icon {
  color: #605e5c !important;
  margin-right: 1px;
  font-size: 16px;
  transition: color 0.2s ease;
}

.submenu-text {
  font-size: 12px;
  color: #323130 !important;
  font-weight: 400;
}

/* Scrollbar - Azure Style */
.navigation-section::-webkit-scrollbar {
  width: 3px;
}

.navigation-section::-webkit-scrollbar-track {
  background: #f3f2f1;
}

.navigation-section::-webkit-scrollbar-thumb {
  background: #0078d4;
  border-radius: 2px;
}

.navigation-section::-webkit-scrollbar-thumb:hover {
  background: #004578;
}

/* Remove Vuetify default styles */
:deep(.v-list-item__prepend) {
  margin-right: -10px;
}

:deep(.v-list-item__append) {
  margin-left: 0;
}

:deep(.v-list-item__content) {
  padding: 0;
}

/* Rail mode adjustments */
:deep(.v-navigation-drawer--rail) .menu-text,
:deep(.v-navigation-drawer--rail) .chevron,
:deep(.v-navigation-drawer--rail) .submenu {
  display: none !important;
}

:deep(.v-navigation-drawer--rail) .menu-item,
:deep(.v-navigation-drawer--rail) .menu-header {
  justify-content: center;
  padding: 0 8px !important;
  min-height: 40px;
}

:deep(.v-navigation-drawer--rail) .menu-icon {
  margin-right: 0 !important;
}

/* Azure Professional Touch */
.menu-active::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0;
  height: 100%;
  width: 3px;
  background: #0078d4;
}

.submenu-active::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0;
  height: 100%;
  width: 2px;
  background: rgba(255, 255, 255, 0.3);
}

.v-avatar img {
  width: 100%;
  height: 100%;
  object-fit: cover;   /* keeps proportions, crops if needed */
  border-radius: 50%;  /* ensures circular fit */
  display: block;
}
</style>