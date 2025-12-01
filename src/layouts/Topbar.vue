<template>
  <v-app-bar flat height="64" class="portal-topbar">

    <!-- LEFT: HAMBURGER MENU & BRAND -->
    <div class="d-flex align-center">
      <v-btn 
        icon 
        variant="text" 
        @click="$emit('toggle-drawer')"
        class="menu-btn mr-0"
      >
        <v-icon color="white" size="25" class="ml-1">mdi-menu</v-icon>
      </v-btn>
    </div>
  
        <!--Logo-->
    <div class="brand-wrapper">
  <img 
    :src="logo" 
    alt="ISMS Logo" 
    class="brand-logo" 
  />
</div>





    <v-spacer />

    <!-- RIGHT: ACTION BUTTONS + PROFILE (FIXED ALIGNMENT) -->
    <div class="d-flex align-center">
      <!-- NOTIFICATION BELL -->
      <v-btn 
        icon 
        variant="text" 
        @click="$emit('toggle-notify')"
        class="action-btn mx-1"
      >
        <v-badge
          :content="unreadCount"
          :model-value="unreadCount > 0"
          color="error"
          dot
          overlap
        >
          <v-icon color="white" size="24">mdi-bell-outline</v-icon>
        </v-badge>
      </v-btn>

      <!-- SETTINGS -->
      <v-btn 
        icon 
        variant="text" 
        @click="router.push('/settings')"
        class="action-btn mx-1"
      >
        <v-icon color="white" size="24">mdi-cog-outline</v-icon>
      </v-btn>

      <!-- USER PROFILE (Aligned properly with icons) -->
      <v-menu location="bottom end" offset="10">
        <template v-slot:activator="{ props }">
          <v-btn 
            variant="text" 
            class="user-profile-btn d-flex align-center"
            v-bind="props"
          >
            <v-avatar size="35" class="mr-2">
  <img :src="profileImg" alt="Admin Profile" />
</v-avatar>
<span class="user-name">Admin</span>
<v-icon color="white" size="18" class="ml-1">mdi-chevron-down</v-icon>
          </v-btn>
        </template>

        <v-list density="compact" class="py-2">
          <v-list-item @click="router.push('/profile')">
            <template #prepend>
              <v-icon size="20">mdi-account-outline</v-icon>
            </template>
            <v-list-item-title>My Profile</v-list-item-title>
          </v-list-item>

          <v-list-item @click="router.push('/settings')">
            <template #prepend>
              <v-icon size="20">mdi-cog-outline</v-icon>
            </template>
            <v-list-item-title>Settings</v-list-item-title>
          </v-list-item>

          <v-divider class="my-1" />

          <v-list-item @click="handleLogout">
            <template #prepend>
              <v-icon size="20">mdi-logout</v-icon>
            </template>
            <v-list-item-title>Sign Out</v-list-item-title>
          </v-list-item>
        </v-list>
      </v-menu>
    </div>
  </v-app-bar>
</template>

<script setup>
import { useRouter } from 'vue-router'
import { computed } from 'vue'
import logo from '../assets/ISMSlogo.png'
import profileImg from '../assets/Profile.png'

const router = useRouter()

const emit = defineEmits(['toggle-drawer','toggle-notify'])

const unreadCount = computed(() => 3)

const handleLogout = () => {
  console.log('Logout clicked')
  router.push('/login')
}
</script>

<style scoped>
.portal-topbar {
  background: linear-gradient(135deg, #0078d4 0%, #0078d4 100%) !important;
  color: white;
  border-bottom: 1px solid rgba(0, 0, 0, 0.1);
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.15) !important;
}

.brand-wrapper {
  display: flex;
  align-items: center;
}

.brand-title {
  font-size: 18px;
  font-weight: 600;
  color: #ffffff;
  line-height: 1.2;
}

.brand-subtitle {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.85);
  line-height: 1.2;
}

.action-btn {
  color: rgba(255, 255, 255, 0.9) !important;
  transition: all 0.2s ease;
}

.action-btn:hover {
  color: #ffffff !important;
  background: rgba(255, 255, 255, 0.1) !important;
}

.menu-btn {
  color: rgba(255, 255, 255, 0.9) !important;
  transition: all 0.2s ease;
}

.menu-btn:hover {
  color: #ffffff !important;
  background: rgba(255, 255, 255, 0.1) !important;
}

.user-profile-btn {
  color: rgba(255, 255, 255, 0.9) !important;
  text-transform: none;
  padding: 6px 10px;
  border-radius: 6px;
  transition: all 0.2s ease;
}

.user-profile-btn:hover {
  color: #ffffff !important;
  background: rgba(255, 255, 255, 0.1) !important;
}

.user-name {
  font-size: 14px;
  font-weight: 500;
  color: rgba(255, 255, 255, 0.9);
}

.user-profile-btn:hover .user-name {
  color: #ffffff;
}

/* Avatar border */
:deep(.v-avatar img) {
  border: 2px solid rgba(255, 255, 255, 0.25);
}

/* Badge - Azure Red */
:deep(.v-badge__badge) {
  height: 8px;
  width: 8px;
  background: #a80000 !important;
  color: white !important;
  font-size: 10px;
  font-weight: 600;
}

/* Azure Dropdown Styling */
:deep(.azure-dropdown) {
  background: #ffffff !important;
  border: 1px solid #d2d0ce !important;
  border-radius: 4px !important;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15) !important;
}

:deep(.dropdown-item) {
  min-height: 40px !important;
  border-radius: 0 !important;
}

:deep(.dropdown-item:hover) {
  background: #f3f2f1 !important;
}

:deep(.dropdown-text) {
  font-size: 14px !important;
  color: #323130 !important;
  font-weight: 400 !important;
}

:deep(.v-list-item__prepend) {
  margin-right: 12px !important;
}

/* Azure Professional Touch - Active States */
:deep(.v-list-item--active.dropdown-item) {
  background: #deecf9 !important;
}

:deep(.v-list-item--active .dropdown-text) {
  color: #0078d4 !important;
  font-weight: 500 !important;
}

:deep(.v-list-item--active .v-icon) {
  color: #0078d4 !important;
}

.brand-wrapper {
  display: flex;
  align-items: center;
  height: 100%;
}

.brand-logo {
  height: 50px;
  width: auto;
  object-fit: contain;
  cursor: pointer;
  margin-left: 8px; 
}

.brand-logo:hover {
  opacity: 0.9;
}
.brand-title {
  display: none; 
}

.brand-subtitle {
  display: none; 
}

.v-avatar img {
  width: 100%;         
  height: 100%;        
  object-fit: cover;   
  border-radius: 50%;  
  display: block;    
}
</style>