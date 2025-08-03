<template>
  <li
    class="flex items-center justify-between bg-gray-500 hover:bg-gray-600 transition-all rounded px-4 py-2"
  >
    <div class="flex items-center gap-3">
      <input
        type="checkbox"
        v-model="todo.done"
        @change="$emit('toggle')"
        class="accent-indigo-500 w-5 h-5"
      />
      <span :class="{ 'line-through text-white': todo.done }" class="text-lg">
        {{ todo.text }}
      </span>
    </div>
    <button
      @click="$emit('remove')"
      class="text-red-white hover:text-red-600 transition"
      title="Hapus"
    >
      🗑️
    </button>
  </li>
</template>

<script>
export default {
  props: {
    todo: Object,
  },
}
</script>
