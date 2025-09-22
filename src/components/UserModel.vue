<template>
  <div v-if="props.visible" class="modal-overlay" @click.self="close">
    <div class="modal-content">
      <h3>Создать нового пользователя</h3>
      <form @submit.prevent="submitForm">
        <div>
          <label for="tags">Метки:</label>
          <input id="tags" v-model="form.tags" type="text" required />
        </div>
        <div>
          <label for="type">Тип:</label>
          <select id="type" v-model="form.accountType">
            <option value="Локальная">Локальная</option>
            <option value="LPAD">LPAD</option>
          </select>
        </div>
        <div>
          <label for="login">Логин</label>
          <input id="login" v-model="form.login" type="text" required />
        </div>
        <div v-if="form.accountType === 'Локальная'">
          <label for="password">Пароль</label>
          <input id="password" v-model="form.password" type="password" required />
        </div>
        <button type="submit">Создать</button>
        <button type="button" @click="close">Отмена</button>
      </form>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { defineEmits, defineProps, watch, reactive } from 'vue'

const props = defineProps<{ visible: boolean }>()
const emit = defineEmits(['close', 'create'])

const form = reactive<{ tags: string; accountType: string; login: string; password: string }>({
  tags: '',
  accountType: 'Локальная',
  login: '',
  password: ''
})

watch(() => props.visible, (newVal) => {
  if (newVal) {
    form.tags = ''
    form.accountType = 'Локальная' 
    form.login = ''
    form.password = ''
  }
})

const close = () => emit('close')

const submitForm = () => {
  emit('create', { ...form })
  close()
}
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0; left: 0; right: 0; bottom: 0;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-content {
  background: #fff;
  padding: 24px;
  border-radius: 10px;
  width: 380px;
  max-width: 90%;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

h3 {
  margin-top: 0;
  margin-bottom: 16px;
  font-size: 1.4em;
  color: #333;
  text-align: center;
}

form {
  display: flex;
  flex-direction: column;
}

div {
  margin-bottom: 12px;
}

label {
  display: block;
  margin-bottom: 4px;
  font-weight: 600;
  color: #555;
}

input, select {
  width: 100%;
  padding: 8px 10px;
  border: 1px solid #ccc;
  border-radius: 6px;
  font-size: 1em;
  box-sizing: border-box;
  transition: border-color 0.2s;
}

input:focus, select:focus {
  outline: none;
  border-color: #66afe9;
  box-shadow: 0 0 8px rgba(102, 175, 233, 0.6);
}

button {
  padding: 10px 16px;
  margin-top: 10px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 1em;
  transition: background-color 0.2s;
}

button[type="submit"] {
  background-color: #bfd962;
  color: white;
}

button[type="submit"]:hover {
  background-color: #a3a3a3;
}

button[type="button"] {
  background-color: #ccc;
  color: #333;
}

button[type="button"]:hover {
  background-color: #bbb;
}
</style>