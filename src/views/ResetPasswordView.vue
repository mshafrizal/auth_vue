<template>
    <main class="flex flex-col justify-center items-center">
        <h1 class="text-2xl mb-2">Reset Password</h1>
        <form class="p-4 shadow-sm rounded-xl mb-6 w-1/2">
            <div class="flex flex-col gap-2">
                <label for="password">New Password</label>
                <input type="password" id="password" required class="border border-slate-200 rounded-sm p-1">
            </div>
            <div class="flex flex-col gap-2 mb-6">
                <label for="confirmPassword">Confirm Password</label>
                <input type="confirmPassword" id="confirmPassword" required class="border border-slate-200 rounded-sm p-1">
            </div>
            <button type="submit" class="text-center w-full rounded-sm h-10 bg-green-700 hover:bg-green-800 cursor-pointer text-white">Save</button>
        </form>
    </main>
</template>