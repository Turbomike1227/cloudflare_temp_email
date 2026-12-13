<script setup>
import { onMounted, onUnmounted, ref, watch } from 'vue'
import { useScopedI18n } from '@/i18n/app'
import { useRouter } from 'vue-router'
import { ExchangeAlt } from '@vicons/fa'

import { useGlobalState } from '../../store'
import { api } from '../../api'
import Login from '../common/Login.vue'
import TelegramAddress from './TelegramAddress.vue'
import AddressManagement from '../user/AddressManagement.vue'
import { getRouterPathWithLang } from '../../utils'
import AddressSelect from '../../components/AddressSelect.vue'

const router = useRouter()

const {
    jwt, settings,
    isTelegram, showUserMailboxes
} = useGlobalState()

const { locale, t } = useScopedI18n('views.index.AddressBar')

const showAddressManage = ref(false)
const autoRefresh = ref(false)
let timer = null

const triggerRefresh = () => {
    window.dispatchEvent(new Event('manual-refresh-mail'))
}

watch(autoRefresh, (val) => {
    if (timer) clearInterval(timer)
    if (val) {
        timer = setInterval(triggerRefresh, 5000)
    }
})

onMounted(async () => {
    await api.getSettings();
});

onUnmounted(() => {
    if (timer) clearInterval(timer)
})
</script>

<template>
    <div>
        <n-card :bordered="false" embedded v-if="!settings.fetched">
            <n-skeleton style="height: 50vh" />
        </n-card>
        <div v-else-if="settings.address">
            <n-alert type="info" :show-icon="false" :bordered="false">
                <n-flex align="center" justify="center" :wrap="true" :size="8">
                    <AddressSelect>
                        <template #actions>
                            <n-button class="address-manage" size="small" tertiary type="primary"
                                @click="showAddressManage = true">
                                <n-icon :component="ExchangeAlt" />
                                更换邮箱
                            </n-button>
                        </template>
                    </AddressSelect>
                    <n-button size="small" tertiary type="primary" @click="triggerRefresh">
                        刷新
                    </n-button>
                    <n-switch v-model:value="autoRefresh" size="small" :round="false">
                        <template #checked>自动刷新中</template>
                        <template #unchecked>自动刷新</template>
                    </n-switch>
                </n-flex>
            </n-alert>
        </div>
        <div v-else-if="isTelegram">
            <TelegramAddress />
        </div>
        <div v-else-if="showUserMailboxes" class="center">
            <n-card :bordered="false" embedded style="max-width: 900px; width: 100%;">
                <AddressManagement />
            </n-card>
        </div>
        <div v-else class="center">
            <n-card :bordered="false" embedded style="max-width: 600px;">
                <n-alert v-if="jwt" type="warning" :show-icon="false" :bordered="false" closable>
                    <span>{{ t('fetchAddressError') }}</span>
                </n-alert>
                <Login />
            </n-card>
        </div>
        <n-modal v-model:show="showAddressManage" preset="card" title="更换 / 创建新邮箱"
            style="width: 520px;">
            <Login :bindUserAddress="async () => { showAddressManage = false; }" />
        </n-modal>
    </div>
</template>

<style scoped>
.n-alert {
    margin-top: 10px;
    margin-bottom: 10px;
    text-align: center;
}

.n-card {
    margin-top: 10px;
}

.center {
    display: flex;
    text-align: start;
    place-items: center;
    justify-content: center;
    margin: 20px;
}

.address-manage {
    flex: 0 0 auto;
    white-space: nowrap;
}
</style>
