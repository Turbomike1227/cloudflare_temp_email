<script setup lang="ts">
import { useLocalStorage } from '@vueuse/core';
// @ts-ignore
import { useGlobalState } from '../../store'
// @ts-ignore
import Login from '../common/Login.vue';

const { jwt } = useGlobalState()
const localAddressCache = useLocalStorage("LocalAddressCache", []);

const bindAddress = async () => {
    // 24mail 模式：只保留最后一次登录的这一个邮箱，覆盖掉之前的所有记录
    // @ts-ignore
    localAddressCache.value = [jwt.value];
}
</script>

<template>
    <div>
        <Login :bindUserAddress="bindAddress" />
    </div>
</template>
