<script setup lang="ts">
import { computed, ref, watch } from 'vue';
import { Head, Link, router, usePage } from '@inertiajs/vue3';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { index, create, show, edit, destroy } from '@/actions/App/Http/Controllers/UserController';
import { Plus, Eye, Pencil, Trash2, Search } from '@lucide/vue';
import { Dialog, DialogContent, DialogHeader, DialogTitle, DialogDescription, DialogFooter } from '@/components/ui/dialog';

interface User {
    id: number;
    name: string;
    email: string;
    created_at: string;
    updated_at: string;
}

defineOptions({
    layout: {
        breadcrumbs: [
            {
                title: 'Usuarios',
                href: '/users',
            },
        ],
    },
});

const props = defineProps<{ users: { data: User[]; from: number | null; to: number | null; total: number; current_page: number; last_page: number; links: { url: string | null; label: string; active: boolean }[]; }; search: string; }>();


const page = usePage();
const currentUserId = computed(() => page.props.auth.user?.id);
const search = ref(props.search ?? '');
let timeout: ReturnType<typeof setTimeout>;

watch(search, (value) => {
    clearTimeout(timeout);
    timeout = setTimeout(() => {
        router.get(index.url(), { search: value || undefined }, { preserveState: true, replace: true });
    }, 300);
});

const userToDelete = ref<User | null>(null);
const isDeleting = ref(false);

function confirmDelete(user: User): void {
    userToDelete.value = user;
}

function deleteUser(id: number, name: string): void {
    if (!userToDelete.value) return;

    isDeleting.value = true,
        router.delete(destroy.url(userToDelete.value.id), {
            preserveScroll: true,
            onFinish: () => {
                isDeleting.value = false;
                userToDelete.value = null;
            },
        });
}

</script>

<template>

    <Head title="Listado de usuarios" />

    <div class="flex flex-col gap-4 p-4">
        <div class="flex items-center justify-between">
            <h1 class="text-2xl font-bold">Listado de usuarios</h1>
            <Button as-child size="sm" class="bg-blue-500 text-white hover:bg-blue-600">
                <Link :href="create.url()">
                    <Plus class="mr-2 h-4 w-4" />
                    Crear usuario
                </Link>
            </Button>
        </div>


        <div class="relative max-w-sm">
            <Search class="absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-muted-foreground" />
            <Input id="search" v-model="search" class="pl-9" type="text" placeholder="Nombre o email" />
        </div>

        <div class="overflow-x-auto rounded-xl border">
            <table class="w-full border-collapse divide-y divide-gray-200 text-sm">
                <thead class="bg-gray-50">
                    <tr>
                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wide">#</th>
                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wide">Nombre
                        </th>
                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wide">Email
                        </th>
                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wide">Creado
                        </th>
                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wide">
                            Acciones</th>
                    </tr>
                </thead>
                <tbody class="bg-white divide-y divide-gray-200">
                    <tr v-if="users.data.length === 0">
                        <td colspan="5" class="px-6 py-4 text-center text-gray-500">No se encontraron usuarios de la
                            busqueda con "{{ search }}".</td>
                    </tr>

                    <tr v-for="(user, index) in users.data" :key="user.id" class="even:bg-gray-50 hover:bg-gray-100">
                        <td class="px-6 py-2 whitespace-nowrap">{{ (users.from ?? 1) + index }}</td>
                        <td class="px-6 py-2 whitespace-nowrap">{{ user.name }}</td>
                        <td class="px-6 py-2 whitespace-nowrap">{{ user.email }}</td>
                        <td class="px-6 py-2 whitespace-nowrap">{{ new Date(user.created_at).toLocaleString() }}</td>
                        <td class="px-6 py-2 whitespace-nowrap">
                            <div class="flex gap-2">
                                <Button as-child size="sm" class="bg-blue-500 text-white hover:bg-blue-600">
                                    <Link :href="show.url(user.id)">
                                        <Eye class="h-4 w-4" />
                                        Ver
                                    </Link>
                                </Button>

                                <Button as-child size="sm" class="bg-green-500 text-white hover:bg-green-600">
                                    <Link :href="edit.url(user.id)">
                                        <Pencil class=" h-4 w-4" />
                                        Editar
                                    </Link>
                                </Button>

                                <Button v-if="user.id !== currentUserId" size="sm"
                                    class="bg-red-500 text-white hover:bg-red-600" @click="confirmDelete(user)">
                                    <Trash2 class=" h-4 w-4" />
                                    Eliminar
                                </Button>
                            </div>
                        </td>
                    </tr>
                </tbody>
            </table>
        </div>

        <div class="flex flex-wrap items-center justify-between gap-4">
            <p class="text-sm text-muted-foreground">
                Mostrando <span class="font-medium">{{ users.from ?? 0 }}</span> a
                <span class="font-medium">{{ users.to ?? 0 }}</span> de
                <span class="font-medium">{{ users.total }}</span> usuarios
                (Página {{ users.current_page }} de {{ users.last_page }})
            </p>

            <div v-if="users.links.length > 3" class="flex flex-wrap gap-1">
                <template v-for="(link, index) in users.links" :key="index">
                    <Link v-if="link.url" :href="link.url" preserve-scroll preserve-state
                        class="px-3 py-1 rounded-md border text-sm font-medium"
                        :class="{ 'bg-blue-500 text-white hover:bg-blue-600': link.active, 'bg-white text-gray-700 hover:bg-gray-100': !link.active }">
                        <span v-html="link.label"></span>
                    </Link>
                    <span v-else-if="link.label === '...'"
                        class="px-3 py-1 rounded-md border text-sm font-medium bg-white text-gray-700"
                        v-html="link.label"></span>
                </template>
            </div>
        </div>

        <Dialog :open="!!userToDelete" @update:open="(open) => { if (!open) userToDelete = null }">
            <DialogContent>
                <DialogHeader>
                    <DialogTitle>¿Eliminar usuario?</DialogTitle>
                    <DialogDescription class="space-y-1">
                        <span class="block">
                            ¿Estás seguro de que deseas eliminar al usuario: <span
                                class="font-semibold">{{ userToDelete?.name }}</span>?
                        </span>
                        <span class="block">
                            Esta acción no se puede deshacer.
                        </span>
                    </DialogDescription>
                </DialogHeader>

                <DialogFooter class="flex justify-end gap-2">
                    <Button variant="outline" @click="userToDelete = null">
                        Cancelar
                    </Button>
                    <Button variant="destructive" @click="deleteUser" :disabled="isDeleting">
                        {{ isDeleting ? 'Eliminando...' : 'Eliminar' }}
                    </Button>
                </DialogFooter>
            </DialogContent>
        </Dialog>

    </div>
</template>
