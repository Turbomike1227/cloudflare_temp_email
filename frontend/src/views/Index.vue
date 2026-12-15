<script setup>
import { defineAsyncComponent, onMounted, watch } from 'vue'
import { useScopedI18n } from '@/i18n/app'
import { useRoute } from 'vue-router'

import { useGlobalState } from '../store'
import { api } from '../api'
import { useIsMobile } from '../utils/composables'
import { FullscreenExitOutlined } from '@vicons/material'

import AddressBar from './index/AddressBar.vue';
import MailBox from '../components/MailBox.vue';
import SendBox from '../components/SendBox.vue';
import AutoReply from './index/AutoReply.vue';
import AccountSettings from './index/AccountSettings.vue';
import Appearance from './common/Appearance.vue';
import Webhook from './index/Webhook.vue';
import Attachment from './index/Attachment.vue';
import About from './common/About.vue';
import SimpleIndex from './index/SimpleIndex.vue';

const { jwt, loading, settings, openSettings, indexTab, globalTabplacement, useSimpleIndex, inboxShowTotal } = useGlobalState()
const message = useMessage()
const route = useRoute()
const isMobile = useIsMobile()

const SendMail = defineAsyncComponent(() => {
  loading.value = true;
  return import('./index/SendMail.vue')
    .finally(() => loading.value = false);
});

const { t } = useScopedI18n('views.Index')

const fetchMailData = async (limit, offset) => {
  if (mailIdQuery.value > 0) {
    const singleMail = await api.fetch(`/api/mail/${mailIdQuery.value}`);
    if (singleMail) return { results: [singleMail], count: 1 };
    return { results: [], count: 0 };
  }
  const pagination = inboxShowTotal.value ? '' : '&pagination=simple';
  return await api.fetch(`/api/mails?limit=${limit}&offset=${offset}${pagination}`);
};

const deleteMail = async (curMailId) => {
  await api.fetch(`/api/mails/${curMailId}`, { method: 'DELETE' });
};

const updateMailReadStatus = async (id, isUnread) => {
  await api.fetch(`/api/mails/${id}/read`, {
    method: 'PATCH',
    body: JSON.stringify({ isUnread }),
    showLoading: false
  })
}

const deleteSenboxMail = async (curMailId) => {
  await api.fetch(`/api/sendbox/${curMailId}`, { method: 'DELETE' });
};

const fetchSenboxData = async (limit, offset) => {
  return await api.fetch(`/api/sendbox?limit=${limit}&offset=${offset}`);
};

const saveToS3 = async (mail_id, filename, blob) => {
  try {
    const { url } = await api.fetch(`/api/attachment/put_url`, {
      method: 'POST',
      body: JSON.stringify({ key: `${mail_id}/${filename}` })
    });
    // upload to s3 by formdata
    const formData = new FormData();
    formData.append(filename, blob);
    await fetch(url, {
      method: 'PUT',
      body: formData
    });
    message.success(t('saveToS3Success'));
  } catch (error) {
    console.error(error);
    message.error(error.message || "save to s3 error");
  }
}

const mailBoxKey = ref("")
const mailIdQuery = ref("")
const showMailIdQuery = ref(false)

const queryMail = () => {
  mailBoxKey.value = Date.now();
}

const clearCurrentMailsOnClose = () => {
  if (!jwt.value) return;
  const apiBase = import.meta.env.VITE_API_BASE || '';
  fetch(`${apiBase}/api/clear_inbox`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${jwt.value}`,
      'Content-Type': 'application/json'
    },
    keepalive: true
  }).catch(() => {});
  jwt.value = '';
  localStorage.removeItem('jwt');
  localStorage.removeItem('LocalAddressCache');
};

watch(route, () => {
  if (!route.query.mail_id) {
    showMailIdQuery.value = false;
    mailIdQuery.value = "";
    queryMail();
  }
})

onMounted(() => {
  if (window.location.hostname === 'admin.599770.xyz') {
    window.location.replace('/admin');
    return;
  }
  window.addEventListener('manual-refresh-mail', queryMail);
  window.addEventListener('beforeunload', () => {
    sessionStorage.setItem('is_reloading', '1');
  });
  if (!sessionStorage.getItem('is_reloading') && performance.getEntriesByType('navigation')[0]?.type !== 'reload') {
    clearCurrentMailsOnClose();
  }

  sessionStorage.removeItem('is_reloading');

  if (route.query.mail_id) {
    showMailIdQuery.value = true;
    mailIdQuery.value = route.query.mail_id;
    queryMail();
  }
})
</script>

<template>
  <div style="max-width: 900px; margin: 0 auto; padding: 0 12px;">
    <div v-if="useSimpleIndex">
      <SimpleIndex :key="Number(inboxShowTotal)" />
    </div>
    <div v-else>
      <AddressBar />
      <div v-if="settings.address" style="margin-top: 10px;">
        <MailBox :key="`${mailBoxKey}:${inboxShowTotal}`" :showEMailTo="false" :showReply="false" :showSaveS3="false"
          :saveToS3="saveToS3" :enableUserDeleteEmail="openSettings.enableUserDeleteEmail"
          :fetchMailData="fetchMailData" :deleteMail="deleteMail" :showFilterInput="false"
          :enableMailReadStatus="openSettings.enableMailReadStatus" :updateMailReadStatus="updateMailReadStatus"
          :enableMailProcessing="false" />
      </div>
      <n-card title="什么是临时邮箱 & 使用必读" size="small" style="margin-top: 12px; text-align: left;" embedded :bordered="false">
        <p style="margin: 4px 0;">1. 临时邮箱仅提供临时接收邮件服务，不具备发送邮件功能。</p>
        <p style="margin: 4px 0;">2. 邮件即收即用，关闭网页后再次打开将自动清理，切勿用于绑定重要账号。</p>
        <p style="margin: 4px 0;">3. 严禁使用本服务从事任何违法违规行为，相关责任由用户自负。</p>
      </n-card>
    </div>
    <section class="seo-content" aria-labelledby="intro-title">
      <header class="seo-hero">
        <span class="eyebrow">599770.xyz · 免费在线服务</span>
        <h1 id="intro-title">免费临时邮箱，快速接收验证码</h1>
        <p class="lead">无需注册，立即生成一次性邮箱地址。用于接收注册确认、登录验证码和临时通知，减少真实邮箱暴露与后续垃圾邮件。</p>
        <a class="jump-link" href="#mailbox">立即创建临时邮箱 ↓</a>
      </header>

      <div class="seo-grid">
        <article class="seo-card">
          <span class="step">01</span><h2>生成专属邮箱地址</h2>
          <p>打开页面即可创建临时邮箱。复制地址并粘贴到需要验证邮箱的网站或应用。</p>
        </article>
        <article class="seo-card">
          <span class="step">02</span><h2>等待邮件自动到达</h2>
          <p>返回收件箱查看验证码、确认链接和其他来信；需要时可手动刷新收件箱。</p>
        </article>
        <article class="seo-card">
          <span class="step">03</span><h2>完成验证后及时清理</h2>
          <p>临时邮箱适合短期、非重要用途。请勿用于银行、政府服务、账号找回或长期通信。</p>
        </article>
      </div>

      <div class="seo-columns">
        <article>
          <h2>为什么使用一次性邮箱？</h2>
          <p>注册、下载或测试服务时，临时邮箱可以帮助你把一次性验证与日常通信分开。它适用于网站注册测试、短期下载验证和开发者测试流程，让主要邮箱少一些不必要的订阅和通知。</p>
          <ul>
            <li>免费在线使用，无需创建账户</li>
            <li>快速接收邮箱验证码与确认邮件</li>
            <li>适配桌面与手机浏览器</li>
            <li>适合短期收件，不建议用于重要账户</li>
          </ul>
        </article>
        <aside class="privacy-note">
          <h2>使用前请了解</h2>
          <p>临时邮箱不适合接收敏感信息或长期保存的邮件。不要用它注册需要找回、续费或承载个人资料的重要账号。请遵守当地法律及目标网站的服务条款。</p>
        </aside>
      </div>

      <div class="seo-faq">
        <h2>常见问题</h2>
        <details><summary>临时邮箱可以接收验证码吗？</summary><p>可以尝试接收发往当前邮箱地址的验证码和确认邮件。不同网站可能会限制一次性邮箱，是否接受由对方平台决定。</p></details>
        <details><summary>使用临时邮箱需要注册吗？</summary><p>当前页面提供免注册的临时收件体验。按页面提示生成地址并查看收件箱即可。</p></details>
        <details><summary>临时邮箱适合绑定重要账号吗？</summary><p>不适合。临时邮箱可能会失效或被清理，请使用你能长期访问的个人邮箱处理重要账号、密码重置和账单通知。</p></details>
        <details><summary>邮件多久会删除？</summary><p>邮箱及邮件的保留和清理规则以服务实际设置为准。请勿把临时收件箱当作长期邮件存储空间。</p></details>
      </div>
    </section>
    <footer class="seo-footer">599770.xyz · 免费临时邮箱与一次性邮箱收件箱</footer>
  </div>
</template>

<style scoped>
.seo-content { margin: 32px 0 20px; color: #26334a; text-align: left; }
.seo-hero { padding: clamp(24px, 5vw, 52px); border: 1px solid #dce7f4; border-radius: 22px; background: radial-gradient(ellipse at 90% 0%, #d9f3ed 0, transparent 42%), linear-gradient(135deg, #f3f8ff, #fff 65%); }
.eyebrow { color: #087e73; font-size: 13px; font-weight: 700; letter-spacing: .08em; }
.seo-hero h1 { margin: 14px 0 10px; color: #14213a; font-size: clamp(28px, 5vw, 42px); line-height: 1.2; }
.lead { max-width: 680px; color: #52627a; font-size: 16px; line-height: 1.8; }
.jump-link { display: inline-block; margin-top: 10px; padding: 11px 18px; border-radius: 10px; background: #087e73; color: white; font-weight: 700; text-decoration: none; }
.seo-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; margin: 18px 0; }
.seo-card, .seo-columns article, .privacy-note, .seo-faq { padding: 20px; border: 1px solid #e4eaf2; border-radius: 16px; background: #fff; }
.step { color: #0b9383; font-size: 12px; font-weight: 800; }
.seo-content h2 { margin: 8px 0; color: #17243d; font-size: 19px; }
.seo-content p, .seo-content li { color: #5b687c; line-height: 1.75; }
.seo-columns { display: grid; grid-template-columns: 1.4fr 1fr; gap: 14px; margin: 18px 0; }
.seo-faq { margin-top: 18px; }
.seo-faq details { padding: 14px 0; border-top: 1px solid #edf0f5; }
.seo-faq summary { color: #26334a; font-weight: 650; cursor: pointer; }
.seo-footer { padding: 22px 8px; color: #7b8798; text-align: center; font-size: 13px; }
@media (max-width: 700px) { .seo-grid, .seo-columns { grid-template-columns: 1fr; } .seo-card, .seo-columns article, .privacy-note, .seo-faq { padding: 16px; } }
</style>
