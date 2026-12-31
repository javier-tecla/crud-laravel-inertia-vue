<script setup lang="ts">
import { Head, Link, useForm } from '@inertiajs/vue3';
import { Lock, Mail, User as UserIcon, ArrowLeft } from '@lucide/vue';
import InputError from '@/components/InputError.vue';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import { index, update } from '@/actions/App/Http/Controllers/UserController';

defineOptions({
    layout: {
        breadcrumbs: [
            { title: 'Usuarios', href: '/users' },
            { title: 'Editar usuario', href: '/users/{id}/edit' },
        ],
    },
});

interface User {
    id: number;
    name: string;
    email: string;
    crated_at: string;
    updated_at: string;
}

const props = defineProps<{ user: User }>();

const form = useForm({
    name: props.user.name,
    email: props.user.email,
    password: '',
    password_confirmation: '',
});

function submit(): void {
    form.put(update.url(props.user.id));
}

</script>

<template>

    <Head title="Editar usuario" />

    <div class="flex flex-col gap-4 p-4">
        <div class="flex items-center justify-between">
            <h1 class="text-2xl font-bold">Editar usuario: {{ props.user.name }}</h1>
            <Button as-child size="sm" class="bg-gray-500 text-white hover:bg-gray-600">
                <Link :href="index.url()">
                    <ArrowLeft class="h-4 w-4" />
                    Volver al listado
                </Link>
            </Button>
        </div>

        <form class="flex max-w-md flex-col gap-4 rounded-xl border p-6" @submit.prevent="submit">
            <div class="flex flex-col gap-2">
                <Label for="name">Nombre</Label>
                <div class="relative">
                    <UserIcon class="absolute left-3 top-3 h-4 w-4 text-muted-foreground" />
                    <Input id="name" v-model="form.name" class="pl-10" type="text" placeholder="Nombre completo" required />
                </div>
                <InputError :message="form.errors.name" />
            </div>

            <div class="flex flex-col gap-2">
                <Label for="name">Email</Label>
                <div class="relative">
                    <Mail class="absolute left-3 top-3 h-4 w-4 text-muted-foreground" />
                    <Input id="email" v-model="form.email" class="pl-10" type="text" placeholder="Correo electrónico" required />
                </div>
                <InputError :message="form.errors.email" />
            </div>

            <div class="flex flex-col gap-2">
                <Label for="password">Contraseña</Label>
                <div class="relative">
                    <Lock class="absolute left-3 top-3 h-4 w-4 text-muted-foreground" />
                    <Input id="password" v-model="form.password" class="pl-10" type="text" placeholder="Contraseña" />
                </div>
                <InputError :message="form.errors.password" />
            </div>

            <div class="flex flex-col gap-2">
                <Label for="password_confirmation">Confirmar contraseña</Label>
                <div class="relative">
                    <Lock class="absolute left-3 top-3 h-4 w-4 text-muted-foreground" />
                    <Input id="password_confirmation" v-model="form.password_confirmation" class="pl-10" type="text" placeholder="Confirmar contraseña" />
                </div>
                <InputError :message="form.errors.password_confirmation" />
            </div>

            <div class="flex gap-2">
                <Button type="submit" class="bg-blue-500 text-white hover:bg-blue-600" :disabled="form.processing">
                    {{ form.processing ? 'Actualizando...' : 'Actualizar' }}
                </Button>
                <Button type="button" class="bg-gray-500 text-white hover:bg-gray-600" as-child >
                    <Link :href="index.url()">Cancelar</Link>
                </Button>
            </div>
        </form>
    </div>
</template>
