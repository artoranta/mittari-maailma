<template>
  <div class="layout-container">
    <UHorizontalNavigation
      v-if="isLoggedIn && path !== 'login'"
      :links="links"
      class="border-b border-gray-200 dark:border-gray-800 navigation"
    />
    <div
      class="user-indicator text-gray-500 font-medium text-sm"
      :style="{ width: $device.isMobile ? '50%' : '100%'}"
      style="position: absolute; top: 14px; right: 0px; text-align: center; pointer-events: none; opacity: 0.8;"
    >
      {{ (user || {}).username }}
    </div>
    <div class="page-content" style="position: relative; z-index: 10; padding: 1rem; height: calc(100% - 49px); display: flex; flex-direction: column; align-items: center; justify-content: center;">
      <slot />
    </div>
    <div class="build-date" style="position: absolute; bottom: 25px; right: 30px; color: grey; font-size: 12px;">
      {{ formatDate($config.public.buildDate) }}
    </div>
  </div>
</template>

<script>
import dayjs from 'dayjs'
import 'dayjs/locale/fi'
import updateLocale from 'dayjs/plugin/updateLocale'
import { mapState } from "pinia"

dayjs.extend(updateLocale)
dayjs.updateLocale('fi', { weekStart: 1 })

export default {
  i18n: {
    inject: true,
  },
  auth: false,
  data() {
    return {
      links: [
        [
          {
            label: this.$device.isMobile ? undefined : this.$t('_links.home'),
            icon: 'i-heroicons-home',
            to: '/',
          },
          {
            label: this.$device.isMobile ? undefined : this.$t('_links.reports'),
            icon: 'i-heroicons-chart-bar',
            to: '/reports',
          },
          {
            label: this.$device.isMobile ? undefined : this.$t('_links.charts'),
            icon: 'i-heroicons-presentation-chart-line',
            to: '/charts',
          },
          {
            label: this.$device.isMobile ? undefined : this.$t('_links.billing'),
            icon: 'i-heroicons-calculator',
            to: '/billing',
          },
        ],
        [
          {
            label: this.$device.isMobile ? undefined : this.$t('_links.logout'),
            icon: 'i-heroicons-arrow-right-end-on-rectangle',
            to: '/logout',
          },
        ],
      ],
    }
  },
  computed: {
    ...mapState(useMain, {
      isLoggedIn: (store) => store.isLoggedIn,
      user: (store) => store.user,
      isAuthenticated: (store) => store.isAuthenticated,
      encryptionKey: (store) => store.encryptionKey,
    }),
    path: () => {
      const route = useRoute()
      return route.path.replace('/', '')
    },
    isPublicBilling() {
      return this.$route.path.replace(/\/+$/, '') === '/billing' && this.$route.query.public === '1'
    },
  },
  watch: {
    user() {
      if (this.user && !this.user?.demo && !this.links[0].some(link => link.to === '/settings')) {
        this.links[0].push(
          {
            label: this.$device.isMobile ? undefined : this.$t('_links.settings'),
            icon: 'i-heroicons-cog-6-tooth',
            to: '/settings',
          },
        )
      }
    },
  },
  mounted() {
  },
  async created () {
    if (this.isPublicBilling) return

    const main = useMain()
    await main.initAuth()

    if (!main.isLoggedIn && this.path !== 'login') {
      const router = useRouter()
      await router.push('/login')
    } else if (main.isLoggedIn && !this.user) {
      await main.getUser()
    }
  },
  methods: {
    formatDate(string) {
      return dayjs(string).locale('fi').format('D.M.YYYY [klo] HH:mm')
    },
  },
}
</script>

<style>
</style>
