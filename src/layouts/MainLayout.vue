<template>
  <q-layout view="lHh Lpr lFf" class="bg-dark text-white">
    <q-header class="bg-transparent q-py-md fixed-top" style="backdrop-filter: none">
      <div
        class="glass-panel q-mx-md q-px-md q-py-sm rounded-borders"
        style="border-radius: 16px; margin-top: 10px"
      >
        <q-toolbar>
          <q-btn flat dense round icon="menu" aria-label="Menu" class="lt-md text-white" />

          <q-toolbar-title
            class="text-weight-bold flex items-center"
            style="font-family: 'Outfit', sans-serif; letter-spacing: -0.5px"
          >
            <q-icon name="bubble_chart" size="28px" class="text-gradient q-mr-sm" />
            <span class="text-gradient">CustOra</span> CRM
          </q-toolbar-title>

          <q-space />

          <div class="gt-sm q-gutter-x-lg flex flex-center">
            <q-btn
              flat
              class="text-grey-4 text-weight-medium hover-text-primary"
              label="Dashboard"
              no-caps
            />
            <q-btn
              flat
              class="text-grey-4 text-weight-medium hover-text-primary"
              label="Contacts"
              no-caps
            />
            <q-btn
              flat
              class="text-grey-4 text-weight-medium hover-text-primary"
              label="Analytics"
              no-caps
            />
            <q-btn
              flat
              class="text-grey-4 text-weight-medium hover-text-primary"
              label="Settings"
              no-caps
            />

            <q-separator vertical color="grey-8" class="q-mx-md" />

            <q-btn flat round class="text-grey-4">
              <q-avatar size="32px">
                <img src="https://cdn.quasar.dev/img/boy-avatar.png" />
              </q-avatar>
            </q-btn>
          </div>
        </q-toolbar>
      </div>
    </q-header>

    <q-page-container>
      <router-view />
    </q-page-container>
  </q-layout>
</template>

<script setup>
// Minimal & Clean
</script>

<style lang="scss" scoped>
.hover-text-primary:hover {
  color: $primary !important;
}
</style>
