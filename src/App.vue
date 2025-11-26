<template>
  <section>
    <img :src="picture" :width="size" :height="size" ref="imageEl" /> <br>
    <h1>ชื่อผู้สมัครงาน : {{ getFullname }}</h1>  
    <h1>อายุ : {{ age }} ปี</h1>
    <h1>เงินเดือน : {{ salary }}</h1>
     <h1>รายได้ต่อปี : {{ salary * 20 }}</h1>

    <button @click="toggleVisible">{{ isVisible ? "ซ่อน" : "แสดง" }} รายละเอียด</button>

    <article v-show="isVisible">
      <p>ที่อยู่ : <span v-html="address"></span></p>
      <p>social : <a :href="social" target="_blank">facebook</a></p>

      <p v-if="hobby.length === 0">ไม่มีงานอดิเรก</p>
      <div v-else>
        <p>งานอดิเรก :</p>
        <ul>
          <li v-for="(item, index) in hobby" :key="index">{{ item }}</li>
        </ul>
      </div>

      <p>ข้อมูลพื้นฐาน :</p>
      <ul>
        <li v-for="(item, key) in general" :key="key">{{ key }} - {{ item }}</li>
      </ul>
    </article>
  </section>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      firtname: "Feemno10",
      lastname: "Mookkeaw",
      nickname: "",
      age: 19,
      address: "<strong>พังงา</strong>",
      picture: "https://cdn-icons-png.flaticon.com/128/3135/3135768.png",
      size: 150,
      social: "https://www.facebook.com/feem.mookkaew.midfield?locale=th_TH",
      hobby: ["ทำสวน", "เล่นเกม", "ทำอาหาร", "ดูทีวี", "ท่องเที่ยว", "เลี้ยงควาย", "เลี้ยงคอนเน่"],
      general: { gender: "ชาย", wieght: 90, height: 175, status: false },
      isVisible: false,
      salary : 20000
    };
  },
   methods: {
    toggleVisible() {
      this.isVisible = !this.isVisible;
    }, 
  computed: {
    getFullname() {
      return this.$firtname + " " + this.$lastname;
      }  
 }
 
  }
};
</script>


<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: left;
  color: #000000;
  margin-top: 60px;
}
</style>
