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
  </div>
</template>


