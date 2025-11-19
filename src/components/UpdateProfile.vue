<template>
    <div class="row mt-4">
        <div class="col-md-5 mx-auto card rounded-3">
            <div class="card-body">
                <h4 class="card-title mb-4">Update Profile</h4>

                <form @submit.prevent="updateProfile">
                    <div class="mb-3">
                        <label for="firstName" class="form-label">First Name</label>
                        <input
                            id="firstName"
                            v-model="form.firstName"
                            type="text"
                            class="form-control"
                            required
                        />
                    </div>

                    <div class="mb-3">
                        <label for="lastName" class="form-label">Last Name</label>
                        <input
                            id="lastName"
                            v-model="form.lastName"
                            type="text"
                            class="form-control"
                            required
                        />
                    </div>

                    <div class="mb-3">
                        <label for="mobileNo" class="form-label">Mobile Number</label>
                        <input
                            id="mobileNo"
                            v-model="form.mobileNo"
                            type="tel"
                            class="form-control"
                            required
                        />
                    </div>

                    <button type="submit" class="btn btn-primary" :disabled="loading">
                        {{ loading ? "Updating..." : "Update Profile" }}
                    </button>
                </form>
            </div>
        </div>
    </div>
</template>

<script setup>
import { reactive, ref } from "vue";
import { Notyf } from "notyf";
import "notyf/notyf.min.css";
import api from "@/api"; // adjust based on your project structure

const form = reactive({
    firstName: "",
    lastName: "",
    mobileNo: "",
});

const loading = ref(false);
const notyf = new Notyf();

const updateProfile = async () => {
    try {
        loading.value = true;

        const token = localStorage.getItem("token"); // or use Pinia if preferred

        await api.put(
            "/users/profile", // adjust endpoint if needed
            {
                firstName: form.firstName,
                lastName: form.lastName,
                mobileNo: form.mobileNo,
            },
            {
                headers: {
                    Authorization: `Bearer ${token}`,
                },
            }
        );

        notyf.success("Profile updated successfully!");
    } catch (error) {
        console.error(error);
        notyf.error("Failed to update profile.");
    } finally {
        loading.value = false;
    }
};
</script>
