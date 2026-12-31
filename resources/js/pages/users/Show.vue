<script setup lang="ts">
import { Head, Link } from '@inertiajs/vue3';
import { ArrowLeft, Calendar, Mail, User } from '@lucide/vue';
import { Button } from '@/components/ui/button';
import { index } from '@/actions/App/Http/Controllers/UserController';

defineOptions({
    layout: {
        breadcrumbs: [
            { title: 'Usuarios', href: '/users' },
            { title: 'Detalle de usuario', href: '/users/{id}' },
        ],
    },
});

interface User {
    id: number;
    name: string;
    email: string;
    created_at: string;
    updated_at: string;
}

defineProps<{ user: User }>();

</script>

<template>

    <Head title="Crear usuario" />

    <div class="flex flex-col gap-4 p-4">
        <div class="flex items-center justify-between">
            <h1 class="text-2xl font-bold">Crear usuario</h1>
            <Button as-child size="sm" class="bg-gray-500 text-white hover:bg-gray-600">
                <Link :href="index.url()">
                    <ArrowLeft class="h-4 w-4"/>
                    Volver al listado
                </Link>
            </Button>
        </div>

        <div class="flex max-w-md flex-col gap-4 rounded-xl border p-6">
            <div class="flex items-center gap-3">
                <User class="h-4 w-4 text-muted-foreground" />
                <div class="flex flex-col gap-1">
                    <span class="text-sm font-semibold">Nombre</span>
                    <span class="text-sm text-muted-foreground">{{ user.name }}</span>
                </div>
            </div>
            <div class="flex items-center gap-3">
                <Mail class="h-4 w-4 text-muted-foreground" />
                <div class="flex flex-col gap-1">
                    <span class="text-sm font-semibold">Email</span>
                    <span class="text-sm text-muted-foreground">{{ user.email }}</span>
                </div>
            </div>
            <div class="flex items-center gap-3">
                <Calendar class="h-4 w-4 text-muted-foreground" />
                <div class="flex flex-col gap-1">
                    <span class="text-sm font-semibold">Creado</span>
                    <span class="text-sm text-muted-foreground">{{new Date(user.created_at).toLocaleString() }}</span>
                </div>
            </div>
        </div>
    </div>
</template>
