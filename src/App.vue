<template>
  <div class="min-h-screen bg-gradient-to-br from-indigo-50 to-blue-100 flex items-center justify-center">
    <div class="bg-white/90 backdrop-blur rounded-2xl shadow-xl ring-1 ring-black/5 p-8 w-full max-w-lg">
      <h1 class="text-3xl font-extrabold mb-6 text-center text-gray-800 tracking-tight">Todo List</h1>
      <div class="flex mb-6">
        <input type="text" placeholder="Add a new todo..." v-model="todoText"
          class="flex-1 px-4 py-2.5 border border-gray-300 rounded-l-lg bg-white/80 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-blue-500" />
        <button @click="addTodo" type="button"
          class="px-5 py-2.5 bg-blue-600 text-white font-semibold rounded-r-lg hover:bg-blue-700 active:bg-blue-800 transition-colors">
          Add
        </button>
      </div>
      <div class="flex gap-3 items-center justify-center mb-4">
        <button
          class="flex items-center gap-2 border rounded-full px-3 py-1.5 bg-white/80 border-black/10 hover:bg-white shadow-sm transition-colors"
          @click="todoFilter('all')">
          <p class="text-sm text-gray-700 font-medium">Total - {{ todos.length }}</p>
        </button>
        <button
          class="flex items-center gap-2 border rounded-full px-3 py-1.5 bg-white/80 border-black/10 hover:bg-white shadow-sm transition-colors"
          @click="todoFilter('complete')">
          <p class="text-sm text-gray-700 font-medium">Complete - {{ completeCount }}</p>
        </button>
        <button
          class="flex items-center gap-2 border rounded-full px-3 py-1.5 bg-white/80 border-black/10 hover:bg-white shadow-sm transition-colors"
          @click="todoFilter('incomplete')">
          <p class="text-sm text-gray-700 font-medium">Incomplete - {{ incompleteCount }}</p>
        </button>
      </div>
      <ul class="space-y-3">
        <li v-for="(todo, index) in filterTodos" :key="todo"
          class="flex items-center justify-between p-4 bg-white rounded-xl shadow-sm hover:shadow-md transition-shadow border border-black/5">
          <div v-if="editIndex != index" class="flex items-center">
            <input type="checkbox" class="form-checkbox h-5 w-5 text-blue-600 mr-3 focus:ring-blue-500"
              v-model="todo.is_complete" />
            <span class="text-gray-800" :class="{ 'line-through text-gray-400': todo.is_complete }">{{ todo.text
              }}</span>
          </div>
          <div v-else>
            <input type="text" v-model="todo.text"
              class="flex-1 px-4 rounded-md py-2 border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-500" />
          </div>
          <div class="flex items-center space-x-2">
            <span v-if="todo.is_complete"
              class="text-xs px-2 py-0.5 rounded-full bg-green-100 text-green-700 font-semibold">Done</span>
            <span v-else
              class="text-xs px-2 py-0.5 rounded-full bg-yellow-100 text-yellow-700 font-semibold">Pending</span>
            <button @click="changeEdit(index)" type="button"
              class="ml-2 text-gray-500 hover:text-blue-600 transition-colors p-1 rounded-md hover:bg-blue-50"
              title="Edit">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24"
                stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                  d="M16.862 3.487a2.25 2.25 0 113.182 3.182L7.5 19.213l-4 1 1-4 12.362-12.726z" />
              </svg>
            </button>
            <button @click="deleteTodo(index)" type="button"
              class="ml-2 text-red-500 hover:text-red-600 transition-colors p-1 rounded-md hover:bg-red-50"
              title="Delete">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24"
                stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
              </svg>
            </button>
          </div>
        </li>
      </ul>
    </div>
  </div>
</template>
<script>
export default {
  data() {
    return {
      todoText: '',
      filter: 'all',
      is_complete: false,
      todos: [],
      editIndex: null,
    }
  },
  watch:{
    todos:{
      deep: true,
      handler(){
            localStorage.setItem('todos',JSON.stringify(this.todos));
      }
    }
  },
  computed: {
    filterTodos() {
      return this.todos.filter(todoItem => {
        if (this.filter == 'all') {
          return true
        } else if (this.filter == 'complete') {
          return todoItem.is_complete
        } else if (this.filter == 'incomplete') {
          return !todoItem.is_complete
        };
      })
    },
    completeCount() {
      return this.todos.filter(todoItem => todoItem.is_complete == true).length
    },
    incompleteCount() {
      return this.todos.filter(todoItem => todoItem.is_complete == false).length
    }
    // isComplete() {
    //   todo.is_complete == 1
    // }
  },
  methods: {
    addTodo() {
      if (this.todoText == '') return;
      const newTodo = {
        text: this.todoText,
        is_complete: false,
      }
      this.todos.push(newTodo);
      this.todoText = '';
    },
    changeEdit(index) {
      if (this.editIndex == null) {
        this.editIndex = index
      } else {
        this.editIndex = null
      }
    },
    deleteTodo(index) {
      this.todos = this.todos.filter((todo, i) => i != index);
    },
    todoFilter(status) {
      this.filter = status
    }
  },
  mounted(){
    this.todos = JSON.parse(localStorage.getItem('todos')) || []
  }
}
</script>
<style scoped></style>
