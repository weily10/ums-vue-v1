<script setup>
import { reactive, ref, computed } from 'vue'
import router from '../router';
import api from '../api/axios.js'

const props = defineProps({
    isLoading: { type: Boolean, default: false },
})


const serverError = ref('')
const submitting = ref(false)
const showPassword = ref(false)
const touched = reactive({ username: false, password: false })

const emit = defineEmits(['submit'])

const roleOptions = [
    { value: 'user', label: 'User' },
    { value: 'admin', label: 'Admin' },
    { value: 'manager', label: 'Manager' },
]

// form model; role defaults to "user" (the `checked` in the original)
const form = reactive({
    username: '',
    password: '',
    role: 'user',
    confirmPassword: ''
})



// replaces Angular's form.invalid (required-only; extend with your own rules)
const errors = computed(() => ({
    username: form.username.trim() ? '' : 'Enter your username.',
    password: form.password ? '' : 'Enter your password.',
    confirmPassword: form.confirmPassword ? '' : 'Confirm your password.'
}))

const isInvalid = computed(() => !!errors.value.username || !!errors.value.password || !!errors.value.confirmPassword)

async function onSubmit() {
    touched.username = touched.password = touched.confirmPassword = true

    serverError.value = ''
    if (submitting.value || isInvalid.value || props.isLoading) return
    if (form.password !== form.confirmPassword) {
        serverError.value = 'Passwords do not match'
        return
    }
    submitting.value = true
    try {
        await api.post('/api/auth/register', {
            username: form.username,
            password: form.password,
            confirmPassword: form.confirmPassword,
        })
        router.push('/login')
    } catch (e) {
        serverError.value = e.response?.data?.message || e.message
    } finally {
        submitting.value = false
    }
}
</script>

<template>
    <div class="login-page d-flex align-items-center justify-content-center min-vh-100 bg-light px-3">
        <div class="card shadow-sm login-card w-100">
            <div class="card-body p-4">
                <h1 class="fw-bold">UMS</h1>
                <slot>
                    <h1 class="h4 mb-1">Sign up</h1>
                    <p class="text-muted mb-4"></p>
                </slot>

                <form novalidate @submit.prevent="onSubmit">
                    <div class="mb-3">
                        <label for="username" class="form-label">Username</label>
                        <input id="username" v-model="form.username" type="text" class="form-control"
                            :class="{ 'is-invalid': touched.username && errors.username }" autocomplete="username"
                            autofocus @blur="touched.username = true" />
                        <div class="invalid-feedback">{{ errors.username }}</div>
                    </div>

                    <div class="mb-3">
                        <label for="password" class="form-label">Password</label>
                        <div class="input-group has-validation">
                            <input id="password" v-model="form.password" :type="showPassword ? 'text' : 'password'"
                                class="form-control" :class="{ 'is-invalid': touched.password && errors.password }"
                                autocomplete="current-password" @blur="touched.password = true" />
                            <button type="button" class="btn btn-outline-secondary" :aria-pressed="showPassword"
                                @click="showPassword = !showPassword">
                                {{ showPassword ? 'Hide' : 'Show' }}
                            </button>
                            <div class="invalid-feedback">{{ errors.password }}</div>
                        </div>
                    </div>

                    <div class="mb-3">
                        <label for="password" class="form-label">Confirm Password</label>
                        <div class="input-group has-validation">
                            <input id="confirm-password" v-model="form.confirmPassword"
                                :type="showPassword ? 'text' : 'password'" class="form-control"
                                :class="{ 'is-invalid': touched.confirmPassword && errors.confirmPassword }"
                                autocomplete="current-password" @blur="touched.confirmPassword = true" />
                            <button type="button" class="btn btn-outline-secondary" :aria-pressed="showPassword"
                                @click="showPassword = !showPassword">
                                {{ showPassword ? 'Hide' : 'Show' }}
                            </button>
                            <div class="invalid-feedback">{{ errors.password }}</div>
                        </div>
                    </div>

                    <fieldset class="mb-4">
                        <legend class="form-label fs-6">Role</legend>
                        <div class="d-flex flex-wrap gap-3">
                            <div v-for="opt in roleOptions" :key="opt.value" class="form-check">
                                <input :id="`role-${opt.value}`" v-model="form.role" type="radio" name="roleGroup"
                                    class="form-check-input" :value="opt.value" />
                                <label :for="`role-${opt.value}`" class="form-check-label">{{ opt.label }}</label>
                            </div>
                        </div>
                    </fieldset>

                    <button type="submit" class="btn btn-primary w-100" :disabled="submitting || isInvalid">
                        <span v-if="submitting" class="spinner-border spinner-border-sm me-2"></span>
                        {{ submitting ? 'Signing up…' : 'Sign up' }}
                    </button>

                </form>
                <div class="text-center mt-3">
                    Already have account?<br> <button class="btn btn-link" @click="router.push('/login')">Login
                        here</button>
                </div>

            </div>
        </div>
    </div>
</template>

<style scoped>
.login-card {
    max-width: 600px;
}
</style>