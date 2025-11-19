<script setup>
import { watch, ref, onBeforeMount } from 'vue';
import { Notyf } from 'notyf';
import { useRouter } from 'vue-router';
import { useGlobalStore } from '../stores/global.js';
import api from '../api.js';

const firstName = ref("");
const lastName = ref("");
const mobileNum = ref("");
const email = ref("");
const password = ref("");
const confirmPass = ref("");
const isEnabled = ref(false);

const notyf = new Notyf();
const router = useRouter();
const { user } = useGlobalStore();

// Watch inputs and enable/disable button
watch([email, password, confirmPass, firstName, lastName, mobileNum], (currentValue) => {
    isEnabled.value = currentValue.every(input => input !== "") && currentValue[1] === currentValue[2];
});

async function handleSubmit() {
    console.log("API URL:", import.meta.env.VITE_COURSE_BOOKING_API); // Debug: show base URL

    try {
        // Check if email already exists
        const checkEmailRes = await api.post('/users/checkEmail', { email: email.value });
        console.log("Check Email Response:", checkEmailRes); // Debug: full response

        // Register user
        const response = await api.post('/users/register', {
            firstName: firstName.value,
            lastName: lastName.value,
            email: email.value,
            mobileNo: mobileNum.value,
            password: password.value
        });

        console.log("Register Response:", response); // Debug: full response

        if (response.status === 201) {
            notyf.success(response.data.message);
            // Clear form
            firstName.value = "";
            lastName.value = "";
            mobileNum.value = "";
            email.value = "";
            password.value = "";
            confirmPass.value = "";
            router.push({ path: '/login' });
        } else {
            notyf.error("Registration Failed. Please contact administrator.");
        }
    } catch (e) {
        console.error("Axios Error:", e.response || e);
        if (e.response && [400, 401, 404, 409].includes(e.response.status)) {
            notyf.error(e.response.data.message);
        } else {
            notyf.error("Registration Failed. Please contact administrator.");
        }
    }
}

onBeforeMount(() => {
    if (user.token) {
        router.push({ path: '/courses' });
    }
});
</script>

<template>
    <div class="container-fluid">
        <h1 class="my-5 pt-3 text-primary text-center">Register Page</h1>
        <div class="row d-flex justify-content-center">
            <div class="col-md-5 border rounded-3 mx-auto p-5">
                <form v-on:submit.prevent="handleSubmit">
                    <div class="mb-3">
                        <label for="fName" class="form-label">First Name</label>
                        <input type="text" class="form-control" id="fName" v-model="firstName" />
                    </div>
                    <div class="mb-3">
                        <label for="lName" class="form-label">Last Name</label>
                        <input type="text" class="form-control" id="lName" v-model="lastName" />
                    </div>
                    <div class="mb-3">
                        <label for="mobile" class="form-label">Mobile Number</label>
                        <input type="text" class="form-control" id="mobile" v-model="mobileNum" />
                    </div>
                    <div class="mb-3">
                        <label for="emailInput" class="form-label">Email Address</label>
                        <input type="email" class="form-control" id="emailInput" v-model="email" />
                    </div>
                    <div class="mb-3">
                        <label for="passwordInput" class="form-label">Password</label>
                        <input type="password" class="form-control" id="passwordInput" v-model="password" />
                    </div>
                    <div class="mb-3">
                        <label for="cpasswordInput" class="form-label">Confirm Password</label>
                        <input type="password" class="form-control" id="cpasswordInput" v-model="confirmPass" />
                    </div>
                    <div class="d-grid mt-5">
                        <button type="submit" class="btn btn-primary btn-block" v-if="isEnabled">Submit</button>
                        <button type="submit" class="btn btn-danger btn-block" disabled v-else>Submit</button>
                    </div>
                </form>
            </div>
        </div>
    </div>
</template>