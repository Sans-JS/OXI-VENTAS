<script setup>
import { ref } from 'vue';

// tus componentes
import Input from '@/Components/TextInput.vue';
import Button from '@/Components/PrimaryButton.vue'; // ajusta nombre si es diferente
import Modal from '@/Components/Modal.vue';

// estado del formulario
const form = ref({
    name: '',
    puesto: '',
    departamento: '',
    estado: 'Activo',
    correo: '',
    telefono: '',
    domicilio: '',
    fecha_dia: '',
    fecha_mes: '',
    fecha_anio: '',
});

// preview de imagen
const preview = ref(null);

const handleImage = (e) => {
    const file = e.target.files[0];
    if (file) {
        preview.value = URL.createObjectURL(file);
    }
};

const submit = () => {
    console.log(form.value);
};
</script>

<template>
    <div class="min-h-screen flex items-center justify-center bg-gray-100 p-4">

        <div class="w-full max-w-5xl bg-gray-200 rounded-2xl shadow-lg p-6">

            <!-- título -->
            <h1 class="text-3xl font-bold text-center mb-6">
                Datos generales
            </h1>

            <div class="flex flex-col md:flex-row gap-6">

                <!-- 📸 columna izquierda -->
                <div class="w-full md:w-1/3 bg-gray-300 rounded-xl p-4 flex flex-col items-center justify-center">

                    <div class="w-full h-64 bg-gray-200 rounded-lg flex items-center justify-center overflow-hidden">
                        <img v-if="preview" :src="preview" class="object-cover w-full h-full" />
                        <span v-else class="text-gray-400">Imagen</span>
                    </div>

                    <label class="mt-4">
                        <input type="file" class="hidden" @change="handleImage">
                            <span
                                class="cursor-pointer inline-flex items-center px-4 py-2 bg-black text-white rounded-full text-sm">
                                + Agregar foto
                            </span>
                    </label>
                </div>

                <!-- 📋 columna derecha -->
                <div class="flex-1 bg-white rounded-xl p-6">

                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">

                        <div>
                            <label>Nombre Completo</label>
                            <Input v-model="form.name" />
                        </div>

                        <div>
                            <label>Puesto</label>
                            <select v-model="form.puesto" class="w-full border rounded-md p-2">
                                <option disabled value="">Seleccionar...</option>
                                <option>Admin</option>
                                <option>Empleado</option>
                            </select>
                        </div>

                        <div>
                            <label>Departamento</label>
                            <Input v-model="form.departamento" />
                        </div>

                        <div>
                            <label>Estado</label>
                            <select v-model="form.estado" class="w-full border rounded-md p-2">
                                <option>Activo</option>
                                <option>Inactivo</option>
                            </select>
                        </div>

                        <div>
                            <label>Correo</label>
                            <Input v-model="form.correo" />
                        </div>

                        <div>
                            <label>Teléfono</label>
                            <Input v-model="form.telefono" />
                        </div>

                        <div>
                            <label>Domicilio</label>
                            <Input v-model="form.domicilio" />
                        </div>

                        <div>
                            <label>Fecha de inicio</label>
                            <div class="flex gap-2">
                                <Input placeholder="DD" v-model="form.fecha_dia" />
                                <Input placeholder="MM" v-model="form.fecha_mes" />
                                <Input placeholder="YYYY" v-model="form.fecha_anio" />
                            </div>
                        </div>

                    </div>

                    <!-- botones -->
                    <div class="flex justify-center md:justify-end gap-4 mt-6">

                        <Button type="button" class="bg-gray-300 text-black hover:bg-gray-400">
                            🗑 Descartar cambios
                        </Button>

                        <Button @click="submit">
                            ➕ Continuar
                        </Button>

                    </div>

                </div>

            </div>

        </div>

    </div>
</template>