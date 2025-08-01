<template>
  <div>
    <div v-if="!quizStarted">
      <h2>Choose to setup the test</h2>
      <form @submit.prevent="startQuiz" class="ui form">
        <div class="field">
          <label>From this language:</label>
          <select v-model="selectedPromptLang" class="ui dropdown">
            <option disabled :value="null">Select a language</option>
            <option v-for="(details, lang) in langDetails" :key="lang" :value="lang">
              {{ details.name }}
            </option>
          </select>
        </div>
        <div class="field">
          <label>To this language:</label>
           <select v-model="selectedAnswerLang" class="ui dropdown">
            <option disabled :value="null">Select a language</option>
            <option v-for="(details, lang) in availableAnswerLangs" :key="lang" :value="lang">
              {{ details.name }}
            </option>
          </select>
        </div>

        <button class="ui primary button" type="submit" :disabled="!selectedPromptLang || !selectedAnswerLang">
          Start Quiz
        </button>
      </form>
    </div>

    <div v-else>
      <h2>Score: {{ score }} out of 5</h2>
      <form action="#" @submit.prevent="onSubmit">
        <div v-for="(item, index) in quizItems" :key="index" class="question-block">
          <div class="ui labeled input fluid">
            <div class="ui label">
              <i :class="langDetails[item.promptLang].flag + ' flag'"></i> {{ langDetails[item.promptLang].name }}
            </div>
            <input type="text" readonly :value="item.promptText"/>
          </div>

          <div class="ui labeled input fluid">
            <div class="ui label">
              <i :class="langDetails[item.answerLang].flag + ' flag'"></i> {{ langDetails[item.answerLang].name }}
            </div>
            <input 
              type="text" 
              placeholder="Enter translation..." 
              v-model="userAnswers[index].answer" 
              :disabled="testOver" 
              autocomplete="off" 
            />
          </div>

        </div>
        <button class="positive ui button" :disabled="testOver">Submit All Answers</button>
      </form>

      <p v-if="testOver" :class="['results', resultClass]">
        <span v-html="result"></span>
      </p>
    </div>
  </div>
</template>

<script>
const getInitialState = () => ({
  quizStarted: false,
  selectedPromptLang: null,
  selectedAnswerLang: null,
  quizItems: [],
  userAnswers: [],
  incorrectAnswers: [],
  result: '',
  resultClass: '',
  score: 0,
  testOver: false
});

export default {
  name: 'vocab-test',
  props: {
    words: {
      type: Array,
      required: true
    }
  },
  data() {
    return {
      ...getInitialState(),
      langDetails: {
        english: { name: 'English', flag: 'united kingdom' },
        german: { name: 'German', flag: 'germany' },
        vietnamese: { name: 'Vietnamese', flag: 'vietnam' }
      }
    };
  },
  computed: {
    availableAnswerLangs() {
      if (!this.selectedPromptLang) return this.langDetails;
      const langs = { ...this.langDetails };
      delete langs[this.selectedPromptLang];
      return langs;
    }
  },
  methods: {
    resetQuiz() {
      Object.assign(this.$data, getInitialState());
    },
    startQuiz() {
      const randomWords = [...this.words.sort(() => 0.5 - Math.random()).slice(0, 5)];
      this.quizItems = randomWords.map(word => ({
        word,
        promptLang: this.selectedPromptLang,
        promptText: word[this.selectedPromptLang],
        answerLang: this.selectedAnswerLang,
      }));
      this.userAnswers = this.quizItems.map(() => ({ answer: '' }));
      this.quizStarted = true;
    },
    onSubmit() {
      let score = 0;
      const incorrect = [];

      this.quizItems.forEach((item, index) => {
        if (this.userAnswers[index].answer === item.word[item.answerLang]) {
          score++;
        } else {
          incorrect.push(item.promptText);
        }
      });

      this.score = score;
      this.testOver = true;
      if (incorrect.length === 0) {
        this.result = 'You got everything correct. Well done!';
        this.resultClass = 'success';
      } else {
        this.result = `<strong>You got the following words wrong:</strong> ${incorrect.join(', ')}`;
        this.resultClass = 'error';
      }

      setTimeout(this.resetQuiz, 5000);
    }
  },
};
</script>

<style scoped>
.question-block {
  margin-bottom: 2em;
  padding-bottom: 1em;
  border-bottom: 1px solid #eee;
}
.results {
  margin: 25px auto;
  padding: 15px;
  border-radius: 5px;
}
.error {
  border: 1px solid #ebccd1;
  color: #a94442;
  background-color: #f2dede;
}
.success {
  border: 1px solid #d6e9c6;
  color: #3c763d;
  background-color: #dff0d8;
}
</style>