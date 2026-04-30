<script setup>
import { Head } from '@inertiajs/vue3';
import EmployeeForm from '@/Components/EmployeeForm.vue';
</script>

<template>
    <Head title="Nuevo empleado" />

    <div class="min-h-screen bg-gray-100 py-10 px-4">

        <!-- contenedor centrado -->
        <div class="max-w-6xl mx-auto">

            <!-- header -->
            <div class="mb-6">
                <h1 class="text-3xl font-bold text-gray-800">
                    Crear empleado
                </h1>
                <p class="text-gray-500">
                    Completa la información del empleado
                </p>
            </div>

            <!-- formulario -->
            <div class="bg-white shadow-xl rounded-2xl p-6">
                <EmployeeForm />
            </div>

        </div>

    </div>
</template>