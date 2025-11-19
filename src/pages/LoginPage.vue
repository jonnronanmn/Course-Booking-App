<script setup>
import { ref, watch, onBeforeMount } from "vue";
import { Notyf } from "notyf";
import { useRouter } from "vue-router";
import { useGlobalStore } from "../stores/global";
import { storeToRefs } from "pinia";
import api from "../api";

const router = useRouter();
const globalStore = useGlobalStore();
const { token, email: userEmail, isAdmin } = storeToRefs(globalStore);
const { getUserDetails } = globalStore;

const email = ref("");
const password = ref("");
const isEnabled = ref(false);
const notyf = new Notyf();

// Enable button only when both inputs are filled
watch([email, password], () => {
    isEnabled.value = email.value.trim() !== "" && password.value.trim() !== "";
});

// Handle login
async function handleSubmit(e) {
    e.preventDefault();

    try {
        const res = await api.post("/users/login", {
            email: email.value,
            password: password.value,
        });

        if (res.data.access) {
            notyf.success("Login Successful");

            // Save token
            localStorage.setItem("token", res.data.access);

            // Update global store
            await getUserDetails(res.data.access);

            // Clear inputs
            email.value = "";
            password.value = "";

            // Redirect to courses
            router.push({ path: "/courses" });
        } else {
            notyf.error("Invalid login response. Please try again.");
        }
    } catch (e) {
        if (e.response && [400, 401, 404].includes(e.response.status)) {
            notyf.error(e.response.data.message);
        } else {
            notyf.error("Login Failed. Please contact administrator.");
        }
    }
}

// Redirect if already logged in
onBeforeMount(() => {
    if (token.value) {
        router.push({ path: "/courses" });
    }
});
</script>

<template>
    <div class="container-fluid">
        <h1 class="my-5 pt-3 text-primary text-center">Login Page</h1>
        <div class="row d-flex justify-content-center">
            <div class="col-md-5 border rounded-3 mx-auto p-5">
                <form @submit.prevent="handleSubmit">
                    <div class="mb-3">
                        <label for="emailInput" class="form-label">Email Address</label>
                        <input type="email" class="form-control" id="emailInput" v-model="email" />
                    </div>
                    <div class="mb-3">
                        <label for="passwordInput" class="form-label">Password</label>
                        <input type="password" class="form-control" id="passwordInput" v-model="password" />
                    </div>
                    <div class="d-grid mt-5">
                        <button type="submit" class="btn btn-primary btn-block" :disabled="!isEnabled">
                            Login
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </div>
</template>