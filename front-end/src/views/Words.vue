<template>
  <div>
    <h1>Words</h1>
    <table id="words" class="ui celled compact table">
      <thead>
        <tr class="center aligned">
          <th><i class="united kingdom flag"></i> English </th>
          <th><i class="germany flag"></i> German </th>
          <th><i class="vietnam flag"></i> Vietnamese </th>
          <th colspan="3">Actions</th>  
        </tr>
      </thead>
      <tr v-for="(word, i) in paginatedWords" :key="i" class="center aligned">
        <td>{{ word.english }}</td>
        <td>{{ word.german }}</td>
        <td>{{ word.vietnamese }}</td>
        <td width="75" class="center aligned">
        <router-link :to="{ name: 'show', params: {id:word._id}}"><i class="eye icon"></i></router-link></td>
        <td width="75" class="center aligned">
        <router-link :to="{ name: 'edit', params: { id: word._id }}"><i class="pencil alternate icon"></i></router-link></td>
        <td width="75" class="center aligned" @click.prevent="onDestroy(word._id)">
          <a :href="`/words/${word._id}`"><i class="trash icon"></i></a></td>
      </tr>
    </table>
    <div class="ui center aligned container">
       <div v-if="totalPages > 1" class="ui pagination menu">
        <a class="item" @click="prevPage" :class="{ disabled: currentPage === 1 }">
          &laquo;
        </a>
        <a v-for="pageNumber in totalPages" :key="pageNumber" class="item" :class="{ active: pageNumber === currentPage }" @click="setPage(pageNumber)">
          {{ pageNumber }}
        </a>
        <a class="item" @click="nextPage" :class="{ disabled: currentPage === totalPages }">
          &raquo;
        </a>
      </div>
    </div>
  </div>
  
</template>

<script>
  import { api } from '../helpers/helpers';

  export default {
    name: 'words',
    data() {
      return {
        words: [],
        currentPage: 1,
        rowsPerPage: 14,
      };
    },
    computed: {
      paginatedWords() {
        const start = (this.currentPage - 1) * this.rowsPerPage;
        const end = start + this.rowsPerPage;
        return this.words.slice(start, end);
      },
      totalPages() {
        return Math.ceil(this.words.length / this.rowsPerPage);
      }
    },
    methods: {
      setPage(pageNumber) {
        this.currentPage = pageNumber;
      },
      nextPage() {
        if (this.currentPage < this.totalPages) {
          this.currentPage++;
        }
      },
      prevPage() {
        if (this.currentPage > 1) {
          this.currentPage--;
        }
      },
    async onDestroy(id) {
      const sure = window.confirm('Are you sure?');
      if (!sure) return;
      await api.deleteWord(id);
      this.flash('Word deleted sucessfully!', 'success');
      const newWords = this.words.filter(word => word._id !== id);
      this.words = newWords;
    }
    },
    async mounted() {
      this.words = await api.getWords();
    }
  };

</script>

<style scoped>
  th, td {
  border: 2px solid rgba(0, 0, 0, 0.2) !important;
}
</style>