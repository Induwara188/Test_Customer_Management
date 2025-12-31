<template>
  <q-page class="bg-dark text-white overflow-hidden">
    <!-- Background Ambient Glows -->
    <div
      class="fixed-top-left blob bg-primary"
      style="top: -10%; left: -10%; animation-delay: 0s"
    ></div>
    <div
      class="fixed-bottom-right blob bg-secondary"
      style="bottom: -10%; right: -10%; animation-delay: 2s"
    ></div>
    <div
      class="fixed-center blob bg-accent"
      style="opacity: 0.08; width: 600px; height: 600px; animation-delay: 4s"
    ></div>

    <!-- Hero Section -->
    <div
      class="row items-center justify-center q-px-md q-pt-xl full-height relative-position"
      style="min-height: 90vh; z-index: 1"
    >
      <div
        class="container column items-center justify-center full-width text-center q-pt-xl"
        style="max-width: 1000px; z-index: 5"
      >
        <!-- Badge -->
        <q-badge
          color="white"
          text-color="dark"
          class="q-mb-lg q-px-md q-py-xs glass-panel text-weight-bold"
          style="border-radius: 20px"
        >
          <q-icon name="rocket_launch" class="q-mr-xs" color="secondary" /> v2.0 Live
        </q-badge>

        <!-- Main Heading -->
        <h1
          class="text-h2 text-md-h1 text-weight-bolder q-mt-none q-mb-md"
          style="line-height: 1.1; letter-spacing: -1px"
        >
          Reimagine Customer <br />
          <span class="text-gradient">Relationships.</span>
        </h1>

        <!-- Subheading -->
        <h2 class="text-h4 text-weight-light text-grey-4 q-mt-none q-mb-lg">
          Accelerate Growth with <span class="text-white text-weight-medium">CustOra</span>.
        </h2>

        <!-- Description -->
        <p class="text-h6 text-grey-5 q-mb-xl" style="max-width: 600px; font-weight: 300">
          The all-in-one CRM platform designed for the future of business. Intelligent, seamless,
          and beautifully efficient.
        </p>

        <!-- Buttons -->
        <div class="row q-gutter-md justify-center">
          <q-btn
            unelevated
            class="btn-glow q-py-sm q-px-xl text-weight-bold text-dark bg-gradient-primary"
            label="Get Started Now"
            no-caps
            size="lg"
            style="
              border-radius: 12px;
              background: linear-gradient(135deg, #26c6da 0%, #00f5ff 100%);
            "
          />
          <q-btn
            outline
            class="glass-panel text-white q-py-sm q-px-lg"
            label="Watch Demo"
            icon="play_circle"
            no-caps
            size="lg"
            style="border-radius: 12px; border-color: rgba(255, 255, 255, 0.2)"
          />
        </div>

        <!-- Trust Indicators -->
        <div class="row items-center q-mt-lg text-grey-6 text-caption justify-center">
          <div class="flex items-center q-mr-md">
            <q-icon name="check_circle" color="primary" class="q-mr-xs" /> Free 14-day trial
          </div>
          <div class="flex items-center">
            <q-icon name="check_circle" color="primary" class="q-mr-xs" /> No credit card required
          </div>
        </div>

        <!-- 3D Visual (Centered Below) -->
        <div
          class="relative-position q-mt-xl display-flex flex-center"
          style="height: 400px; width: 100%"
        >
          <div class="floating-composition">
            <!-- Central Glass Cube -->
            <div
              class="glass-card absolute-center flex flex-center column shadow-24"
              style="
                width: 280px;
                height: 320px;
                z-index: 10;
                border: 1px solid rgba(255, 255, 255, 0.15);
                transform: translate(-50%, -50%);
              "
            >
              <q-avatar size="80px" class="q-mb-md glass-panel shadow-5">
                <q-icon name="bolt" color="primary" size="40px" />
              </q-avatar>
              <div class="text-h4 text-weight-bold text-white q-mb-xs">2.4M+</div>
              <div class="text-grey-4">Active Leads</div>

              <div class="q-mt-md full-width q-px-lg">
                <div class="row items-center justify-between q-mb-xs">
                  <span class="text-caption text-grey-5">Growth</span>
                  <span class="text-caption text-positive">+12.5%</span>
                </div>
                <q-linear-progress value="0.7" color="secondary" track-color="grey-9" rounded />
              </div>
            </div>

            <!-- Floating Card 1 (Back Left) -->
            <div
              class="glass-card absolute column flex-center text-center"
              style="
                width: 200px;
                height: 140px;
                top: 50%;
                left: -180px;
                transform: translateY(-50%) rotate(-5deg);
                z-index: 5;
                opacity: 0.9;
              "
            >
              <div class="q-pa-md">
                <q-icon name="pie_chart" color="accent" size="24px" class="q-mb-sm" />
                <div class="text-h6">Analytics</div>
                <div class="text-caption text-grey-5">Real-time data flow</div>
              </div>
            </div>

            <!-- Floating Card 2 (Front Right) -->
            <div
              class="glass-card absolute column flex-center text-center"
              style="
                width: 200px;
                height: 140px;
                top: 50%;
                right: -180px;
                transform: translateY(-50%) translateZ(20px) rotate(5deg);
                z-index: 8;
              "
            >
              <div class="q-pa-md h-full column flex-center">
                <div class="col-auto q-mb-sm">
                  <q-avatar size="40px" class="bg-gradient-secondary text-white">
                    <q-icon name="person" />
                  </q-avatar>
                </div>
                <div class="col">
                  <div class="text-subtitle2">New Client</div>
                  <div class="text-caption text-grey-4">Just signed up</div>
                </div>
              </div>
            </div>

            <!-- Abstract Shapes -->
            <div
              class="absolute bg-primary"
              style="
                width: 100px;
                height: 100px;
                border-radius: 50%;
                filter: blur(40px);
                top: 50%;
                left: 50%;
                transform: translate(-50%, -50%);
                z-index: 1;
              "
            ></div>
          </div>
        </div>
      </div>
    </div>

    <!-- Metrics Section -->
    <div class="row justify-center q-px-md q-pb-xl relative-position" style="z-index: 2">
      <div class="container full-width" style="max-width: 1400px">
        <div class="row q-col-gutter-lg">
          <div class="col-12 col-sm-6 col-md-3" v-for="(metric, index) in metrics" :key="index">
            <div class="glass-card q-pa-lg">
              <div class="row items-center justify-between q-mb-md">
                <q-icon
                  :name="metric.icon"
                  :color="metric.color"
                  size="28px"
                  class="glass-panel q-pa-xs rounded-borders"
                />
                <q-icon name="trending_up" color="positive" v-if="metric.trend > 0" />
              </div>
              <div
                class="text-grey-5 text-subtitle2 uppercase q-mb-xs"
                style="letter-spacing: 1px; font-size: 0.75rem"
              >
                {{ metric.label }}
              </div>
              <div class="text-h4 text-weight-bold">{{ metric.value }}</div>
              <div class="text-caption q-mt-sm">
                <span class="text-positive text-weight-bold" v-if="metric.trend > 0"
                  >+{{ metric.trend }}%</span
                >
                <span class="text-grey-6 q-ml-xs">vs last month</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Recent Activity Section -->
    <div class="row justify-center q-px-md q-py-xl" style="z-index: 2">
      <div class="container full-width" style="max-width: 1000px">
        <h3 class="text-h5 text-weight-bold q-mb-lg">Recent Activities</h3>

        <div class="column q-gutter-y-md">
          <div class="glass-card q-pa-md row items-center" v-for="i in 3" :key="i">
            <div class="col-auto q-mr-md">
              <q-avatar rounded size="48px" class="glass-panel">
                <q-icon :name="getActivityIcon(i)" :color="getActivityColor(i)" />
              </q-avatar>
            </div>
            <div class="col">
              <div class="text-subtitle1 text-weight-medium text-white">
                {{ getActivityTitle(i) }}
              </div>
              <div class="text-caption text-grey-5">2 hours ago</div>
            </div>
            <div class="col-auto">
              <q-btn flat round icon="chevron_right" color="grey-6" />
            </div>
          </div>
        </div>
      </div>
    </div>
  </q-page>
</template>

<script setup>
const metrics = [
  { label: 'Active Accounts', value: '1,240', icon: 'groups', color: 'cyan-4', trend: 15 },
  { label: 'New Leads', value: '340', icon: 'bar_chart', color: 'purple-4', trend: 8 },
  { label: 'Revenue', value: '$45,800', icon: 'attach_money', color: 'green-4', trend: 24 },
  {
    label: 'Satisfaction',
    value: '92%',
    icon: 'sentiment_very_satisfied',
    color: 'pink-4',
    trend: 2,
  },
]

const getActivityIcon = (i) => (i === 1 ? 'person_add' : i === 2 ? 'receipt_long' : 'support_agent')
const getActivityColor = (i) => (i === 1 ? 'primary' : i === 2 ? 'positive' : 'warning')
const getActivityTitle = (i) =>
  i === 1
    ? 'New Lead: Sarah Jones'
    : i === 2
      ? 'Deal Closed: Project Alpha ($12k)'
      : 'Support Ticket Resolved: #4502'
</script>

<style lang="scss" scoped>
.blob {
  position: absolute;
  width: 500px;
  height: 500px;
  border-radius: 50%;
  filter: blur(80px);
  opacity: 0.15;
  animation: blob-move 10s infinite alternate ease-in-out;
  z-index: 0;
}

@keyframes blob-move {
  0% {
    transform: translate(0, 0) scale(1);
  }
  100% {
    transform: translate(20px, -20px) scale(1.1);
  }
}

.perspective-container {
  perspective: 1000px;
}

.floating-composition {
  position: relative;
  width: 300px;
  height: 300px;
  margin: 0 auto; /* Centering the block */
  transform-style: preserve-3d;
  animation: float 6s ease-in-out infinite;
}

@keyframes float {
  0%,
  100% {
    transform: translateY(0) rotateY(-5deg);
  }
  50% {
    transform: translateY(-20px) rotateY(5deg);
  }
}

.bg-gradient-secondary {
  background: linear-gradient(135deg, $primary, $secondary);
}
</style>
