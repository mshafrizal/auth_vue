<script setup lang="ts">
import type { RouterLink } from 'vue-router';

</script>

<template>
    <main class="flex flex-col justify-center items-center">
        <h1 class="text-2xl mb-6">Login</h1>
        <form class="p-4 shadow-sm rounded-xl mb-6 w-1/2">
            <div class="flex flex-col gap-2">
                <label for="email">Email</label>
                <input type="email" id="email" required class="border border-slate-200 rounded-sm p-1">
            </div>
            <div class="flex flex-col gap-2 mb-6">
                <label for="password">Password</label>
                <input type="password" id="password" required class="border border-slate-200 rounded-sm p-1">
            </div>
            <button type="submit" class="text-center w-full rounded-sm h-10 bg-green-700 hover:bg-green-800 cursor-pointer text-white">Login</button>
        </form>
        <RouterLink to="/forgot-password" class="mb-2">Forgot Password?</RouterLink>
        <RouterLink to="/register">Click here to register</RouterLink>
    </main>
</template>