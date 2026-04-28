<script setup lang="ts">
import { ref } from 'vue'

export interface Tarefa {
  id: number
  texto: string
  concluida: boolean
}

const novaTarefaTexto = ref('')
const listatarefas = ref<Tarefa[]>([])

function salvaTarefa() {
  if (novaTarefaTexto.value.trim() === '') return

  const novaTarefa: Tarefa = {
    id: Date.now(),
    texto: novaTarefaTexto.value,
    concluida: false
  }

  listatarefas.value.push(novaTarefa)
  novaTarefaTexto.value = ''
}

function alternarStatus(id: number) {
  const tarefa = listatarefas.value.find(t => t.id === id)

  if (tarefa) {
    tarefa.concluida = !tarefa.concluida
  }
}
</script>

<template>
  <div class="container mt-5">
    <div class="row justify-content-center">
      <div class="col-md-8">

        <h2 class="text-center mb-4">Lista de Tarefas</h2>

        <div class="input-group mb-4">
          <input
            v-model="novaTarefaTexto"
            type="text"
            class="form-control"
            placeholder="Digite uma nova tarefa..."
            @keyup.enter="salvaTarefa"
          />

          <button
            class="btn btn-success"
            @click="salvaTarefa"
          >
            Adicionar
          </button>
        </div>

        <table class="table table-bordered table-hover text-center">
          <thead class="table-dark">
            <tr>
              <th>#</th>
              <th>Tarefa</th>
              <th>Status</th>
              <th>Ação</th>
            </tr>
          </thead>

          <tbody>
            <tr v-for="(item, index) in listatarefas" :key="item.id">
              <td>{{ index + 1 }}</td>
              <td>{{ item.texto }}</td>

              <td>
                <span
                  v-if="!item.concluida"
                  class="badge bg-warning text-dark"
                >
                  Pendente
                </span>

                <span
                  v-else
                  class="badge bg-success"
                >
                  Concluída
                </span>
              </td>

              <td>
                <button
                  @click="alternarStatus(item.id)"
                  :class="item.concluida ? 'btn btn-outline-secondary btn-sm' : 'btn btn-outline-success btn-sm'"
                >
                  {{ item.concluida ? 'Desfazer' : 'Concluir' }}
                </button>
              </td>
            </tr>
          </tbody>
        </table>

      </div>
    </div>
  </div>
</template>

<style>
.button {
  border-radius: 50%;
}
</style>