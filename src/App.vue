<script>
  import axios from 'axios'

  export default {
    data() {
      return {
        city: "",
        error: "",
        info: null,
      }
    },
    computed: {
      cityName() {
        return '"' + this.city + '"'
      },
      showTemp() {
        return "Temperature: " + this.info.main.temp
      },
      showFeelsLike() {
        return "Feels like: " + this.info.main.feels_like
      },
      showMinTemp() {
        return "Minimal temperature: " + this.info.main.temp_min
      },
      showMaxTemp() {
        return "Maximal temperature: " + this.info.main.temp_max
      },
    },
    methods: {
      getWeather() {
        if (this.city.trim().length < 2) {
          this.error = "More than 1 character name is needed"
          return false
        }
        this.error = "";

        axios.get(`https://api.openweathermap.org/data/2.5/weather?q=${this.city}&units=metric&appid=f2f0eebc3a0d84c6ec346f649064112f`)
          .then(res => (this.info = res.data))
      }
    }
  }
</script>

<template>
  <div class="wrapper">
    <h1>Weather forecast</h1>
    <p>Find out the weather in {{ city == "" ? "your city" : cityName }}</p>
    <input type="text" v-model="city" placeholder="enter city">
    <button v-if="city != ''" @click="getWeather()">Get forecast</button>
    <button disabled v-else>Enter the city</button>
    <p class="error">{{ error }}</p>

    <div v-if="info != null">
      <!-- <p>{{ info }}</p> -->
      <p>{{ showTemp }}</p>
      <p>{{ showFeelsLike }}</p>
      <p>{{ showMinTemp }}</p>
      <p>{{ showMaxTemp }}</p>
    </div>
  </div>
</template>

<style scoped>
.error {
  color: #d03939;
}

.wrapper {
  width: 900px;
  height: 500px;
  border-radius: 50px;
  padding: 20px;
  background: #1f0f24;
  text-align: center;
  color: #fff;
  /* display: flex;
  justify-content: center;
  align-items: center; */
}

.wrapper h1 {
  margin-top: 50px;
}

.wrapper p {
  margin-top: 20px;
}

.wrapper input {
  margin-top: 30px;
  background: transparent;
  border: 0;
  border-bottom: 2px solid #110813;
  color: #fcfcfc;
  font-size: 14px;
  padding: 5px 8px;
  outline: none;
}

.wrapper input:focus {
  border-bottom-color: #6e2d7d;
}

.wrapper button {
  background: #e3bc4b;
  color: #fff;
  border-radius: 10px;
  border: 2px solid #b99935;
  padding: 10px 15px;
  margin-left: 20px;
  cursor: pointer; 
  transition: transform 500ms ease;
}

.wrapper button:hover {
  transform: scale(1.05) translateY(-3px);
}

.wrapper button:disabled {
  background: #746027;
  cursor: not-allowed;
}
</style>
