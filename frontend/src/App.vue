<script setup>
import {
  darkTheme,
} from 'naive-ui'
import { computed, onMounted, watchEffect } from 'vue'
import { useHead } from '@unhead/vue'
import { useI18n } from 'vue-i18n'
import { useGlobalState } from './store'
import { useIsMobile } from './utils/composables'
import Header from './views/Header.vue';
import Footer from './views/Footer.vue';
import { api } from './api'
import { getNaiveLocaleConfig } from './i18n/naive-locale'
import { naiveRtl } from './i18n/naive-rtl'
import { getLocaleDirection } from './i18n/locale-registry'
import { DEFAULT_LOCALE, isSupportedLocale } from './i18n/utils'
import { APP_CONFIG } from './config'

const {
  isDark, loading, useSideMargin, telegramApp, isTelegram
} = useGlobalState()
const adClient = APP_CONFIG.GOOGLE_AD_CLIENT;
const adSlot = APP_CONFIG.GOOGLE_AD_SLOT;
const { locale } = useI18n({ useScope: 'global' });
const theme = computed(() => isDark.value ? darkTheme : null)
const localeConfig = computed(() => getNaiveLocaleConfig(isSupportedLocale(locale.value) ? locale.value : DEFAULT_LOCALE))
const direction = computed(() => getLocaleDirection(isSupportedLocale(locale.value) ? locale.value : DEFAULT_LOCALE))
const rtlConfig = computed(() => direction.value === 'rtl' ? naiveRtl : undefined)
const ARABIC_FONT_FAMILY = "'Noto Sans Arabic', system-ui, -apple-system, 'Segoe UI', Tahoma, Arial, sans-serif"
const themeOverrides = computed(() => ({ common: { primaryColor: '#0d8b82', primaryColorHover: '#08776f', primaryColorPressed: '#06645e', borderRadius: '12px', ...(direction.value === 'rtl' ? { fontFamily: ARABIC_FONT_FAMILY } : {}) } }))
const isMobile = useIsMobile()
const showSideMargin = computed(() => !isMobile.value && useSideMargin.value);
const showAd = computed(() => !isMobile.value && adClient && adSlot);
const gridMaxCols = computed(() => showAd.value ? 8 : 12);

watchEffect(() => {
  if (typeof document === 'undefined') return
  document.documentElement.lang = isSupportedLocale(locale.value) ? locale.value : DEFAULT_LOCALE
  document.documentElement.dir = direction.value
})

if (showAd.value) {
  useHead({
    script: [{
      src: `https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=${adClient}`,
      async: true,
      crossorigin: 'anonymous',
    }],
  })
}

onMounted(async () => {
  try {
    await api.getUserSettings();
  } catch (error) {
    console.error(error);
  }

  const token = APP_CONFIG.CF_WEB_ANALY_TOKEN;

  const exist = document.querySelector('script[src="https://static.cloudflareinsights.com/beacon.min.js"]') !== null
  if (token && !exist) {
    const script = document.createElement('script');
    script.defer = true;
    script.src = 'https://static.cloudflareinsights.com/beacon.min.js';
    script.dataset.cfBeacon = `{ token: ${token} }`;
    document.body.appendChild(script);
  }

  // check if google ad is enabled
  if (showAd.value) {
    (window.adsbygoogle = window.adsbygoogle || []).push({});
    (window.adsbygoogle = window.adsbygoogle || []).push({});
  }


  // check if telegram is enabled
  const enableTelegram = APP_CONFIG.IS_TELEGRAM;
  if (
    (typeof enableTelegram === 'boolean' && enableTelegram === true)
    ||
    (typeof enableTelegram === 'string' && enableTelegram === 'true')
  ) {
    await new Promise((resolve, reject) => {
      const script = document.createElement('script');
      script.src = 'https://telegram.org/js/telegram-web-app.js';
      script.onload = resolve;
      script.onerror = reject;
      document.body.appendChild(script);
    });
    telegramApp.value = window.Telegram?.WebApp || {};
    isTelegram.value = !!window.Telegram?.WebApp?.initData;
  }
});
</script>

<template>
  <n-config-provider class="app-theme" :data-theme="isDark ? 'dark' : 'light'" :locale="localeConfig.locale" :date-locale="localeConfig.dateLocale" :theme="theme" :theme-overrides="themeOverrides" :rtl="rtlConfig">
    <n-global-style />
    <n-spin description="loading..." :show="loading">
      <n-notification-provider container-style="margin-top: 60px;">
        <n-message-provider container-style="margin-top: 20px;">
          <n-grid x-gap="12" :cols="gridMaxCols">
            <n-gi v-if="showSideMargin" span="1">
              <div class="side" v-if="showAd">
                <ins class="adsbygoogle" style="display:block" :data-ad-client="adClient" :data-ad-slot="adSlot"
                  data-ad-format="auto" data-full-width-responsive="true"></ins>
              </div>
            </n-gi>
            <n-gi :span="!showSideMargin ? gridMaxCols : (gridMaxCols - 2)">
              <div class="main">
                <n-space vertical>
                                    <n-layout>
                    <Header />
                    <router-view></router-view>
                  </n-layout>
                  <Footer />
                </n-space>
              </div>
            </n-gi>
            <n-gi v-if="showSideMargin" span="1">
              <div class="side" v-if="showAd">
                <ins class="adsbygoogle" style="display:block" :data-ad-client="adClient" :data-ad-slot="adSlot"
                  data-ad-format="auto" data-full-width-responsive="true"></ins>
              </div>
            </n-gi>
          </n-grid>
          <n-back-top />
        </n-message-provider>
      </n-notification-provider>
    </n-spin>
  </n-config-provider>
</template>


<style>
body { min-height: 100vh; margin: 0; background: radial-gradient(ellipse at 8% 2%, #d9f2ee 0, transparent 30%), radial-gradient(ellipse at 95% 12%, #e3eafe 0, transparent 28%), #f5f8fc; }
.app-theme { min-height: 100vh; --site-surface: rgba(255,255,255,.88); --site-border: #e0e8f1; }
.app-theme .n-layout, .app-theme .n-layout-header { background: transparent; }
.app-theme .n-card { border: 1px solid var(--site-border); border-radius: 16px; box-shadow: 0 8px 28px rgba(30,55,90,.055); }
.app-theme .n-page-header { margin: 12px; padding: 12px 16px; border: 1px solid var(--site-border); border-radius: 16px; background: var(--site-surface); box-shadow: 0 6px 22px rgba(30,55,90,.045); }
.app-theme[data-theme="dark"] { --site-surface: rgba(28,35,48,.94); --site-border: #343f51; }
body:has(.app-theme[data-theme="dark"]) { background: radial-gradient(ellipse at 8% 2%, #183b3c 0, transparent 32%), radial-gradient(ellipse at 95% 12%, #252d49 0, transparent 30%), #141a24; color-scheme: dark; }
.app-theme[data-theme="dark"] .n-card, .app-theme[data-theme="dark"] .n-page-header { box-shadow: 0 8px 28px rgba(0,0,0,.16); }
html:lang(ar) body {
  font-family: 'Noto Sans Arabic', system-ui, -apple-system, 'Segoe UI', Tahoma, Arial, sans-serif;
  line-height: 1.7;
}

.n-switch {
  margin-inline-start: 10px;
  margin-inline-end: 10px;
}

@media (hover: none) and (pointer: coarse) and (max-width: 1024px) {
  :where(input, textarea, select, [contenteditable="true"]) {
    font-size: 16px !important;
  }

  :where(.n-input, .n-input-number, .n-base-selection, .n-input-group-label) {
    --n-font-size: 16px !important;
  }
}
</style>

<style scoped>
.side {
  height: auto;
}

.main {
  height: auto;
  text-align: center;
}

.n-grid,
.n-gi,
.n-space {
  height: auto;
}
</style>

