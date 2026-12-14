<template>
  <div class="website">

    <header>
      <h1>AfterSchool</h1>

      <nav>
        
        <a href="#home" v-on:click="showProduct = true; showAbout = false">Home</a>
        <a href="#classes" v-on:click="showProduct = true; showAbout = false">Classes</a>
        <a href="#about" v-on:click="showProduct = true; showAbout = true">About</a>

        <button v-on:click="toggleCheckout"
        v-bind:disabled="cart.length === 0">
        Basket ({{ cart.length }})
       </button>
      
      </nav>
    </header>
      <main v-if="showProduct && !showAbout" id="home">
    
      <h2>Discover After-School Activities</h2>

      <p>Find exciting classes and activities for students.</p>
      
      <p id="classes">Or choose from a list:</p>
      <input type="text" v-model="search" placeholder="Search lessons">
      <div class="sorting">
      
      <p>Sort by:</p>

      <select v-model="attribute">
      <option>Subject</option>
      <option>Location</option>
      <option>Price</option>
      <option>Spaces</option>
      </select>

      <p>Order:</p>

       <select v-model="order">
       <option value="Ascending">Lowest to Highest</option>
       <option value="Descending">Highest to Lowest</option>
       
      </select>
      
       </div>      
      
       <div class="lessons-grid">
      <p v-if="sortedLessons.length === 0">No lessons found.</p>
       <div class="lesson-card" v-for="lesson in sortedLessons" :key="lesson.id">
      
        <img :src="'/afterschoolfrontend' + lesson.image" :alt="lesson.alt">

        <h3>{{ lesson.subject }}</h3>

        <p>Location: {{ lesson.location }}</p>

        <p>Price: £{{ lesson.price }}</p> 

        <p>Spaces: {{ lesson.spaces - cartItemCount(lesson.id) }}</p>
    
        <button v-on:click="addItem(lesson)"v-bind:disabled="!canAddToCart(lesson)">Add to Basket
        </button>
        

        </div>
       </div>
        
        </main>
        <main v-else-if="showProduct && showAbout" id="about">

  <div class="about-banner">
    <h2>About AfterSchool</h2>
    <p>Inspiring students. Developing skills. Building confidence.</p>
  </div>

  <div class="about-section">

    <h2>Who We Are</h2>

    <p>
      AfterSchool is an online platform designed to help students
      discover educational and recreational activities outside
      their regular school hours. Our platform brings together
      a variety of subjects, allowing students to explore their
      interests and develop new skills.
    </p>

    <h2>Our Mission</h2>

    <p>
      Our mission is to make additional learning accessible,
      enjoyable and engaging. We believe that every student
      should have the opportunity to improve their knowledge,
      build confidence and discover their full potential
      through meaningful learning experiences.
    </p>

    <h2>What We Offer</h2>

    <p>
      We offer a wide range of activities, including Mathematics,
      English, Computer Science, History, Geography, Economics,
      Art, Sociology, Physical Education and Design Technology.
      Students can explore available lessons, compare prices
      and locations, and book their preferred activities online.
    </p>

    <h2>Why Choose AfterSchool?</h2>

    <div class="about-grid">

      <div class="about-card">
        <h3>Variety of Subjects</h3>
        <p>
          Explore academic, creative and physical activities
          based on your personal interests.
        </p>
      </div>

      <div class="about-card">
        <h3>Affordable Learning</h3>
        <p>
          Compare lesson prices and choose activities
          that suit your budget.
        </p>
      </div>

      <div class="about-card">
        <h3>Easy Online Booking</h3>
        <p>
          Search for lessons, check available spaces and
          book activities through our online platform.
        </p>
      </div>

    </div>

    <h2>Start Your Learning Journey</h2>

       <p>
          Discover new opportunities, develop your abilities
           and take the next step towards achieving your goals
           with AfterSchool.
       </p>

        <button v-on:click="showAbout = false">
          Explore Our Lessons
        </button>

        </div>

        </main>
        <main v-else>

        <h2>Shopping Cart</h2>

         <div v-for="lesson in lessons" :key="lesson.id">
         <div v-if="cartItemCount(lesson.id) > 0">
         <h3>{{ lesson.subject }}</h3>
         <p>Location: {{ lesson.location }}</p>
         <p>Price: £{{ lesson.price }}</p>
         <p>Quantity: {{ cartItemCount(lesson.id) }}</p>
         <button v-on:click="removeItem(lesson)"> Remove from Basket
         </button>
       </div>
          </div>
         <h2>Checkout</h2>
          <p>Name:<input v-model="name"></p>
          <p>Phone:<input v-model="phone"></p>
          <button v-on:click="submitOrder"
          v-bind:disabled="!canCheckout">Checkout
         </button>
    </main>
    </div>
    </template>

<script>


export default {
  data() {
    return {
      cart: [],
      name: "",
      phone: "",
      showProduct: true,
      showAbout: false,
      attribute: "Subject",
      order: "Ascending",
      search: "",
      lessons: [],
      };
  },
  
  created: function() {
  fetch("https://afterschoolbackend-efxo.onrender.com/lessons")
    .then(response => response.json())
    .then(data => {
      this.lessons = data;
    });
},


  computed: {
             canCheckout: function() {
            return /^[A-Za-z]+$/.test(this.name) &&
             /^[0-9]+$/.test(this.phone);
           },
            sortedLessons: function() {
             let attribute = this.attribute;
             let order = this.order;
             let lessons = this.lessons.filter(lesson =>
             lesson.subject.toLowerCase().includes(this.search.toLowerCase()) ||
            lesson.location.toLowerCase().includes(this.search.toLowerCase())
           );
             let vue = this;

             function compare(a,b) {
             let first;
             let second;

            if (attribute === "Subject") {
                first = a.subject;
                second = b.subject;
            }

            if (attribute === "Location") {
                first = a.location;
                second = b.location;
            }

            if (attribute === "Price") {
                first = a.price;
                second = b.price;
            }

            if (attribute === "Spaces") {
                first = a.spaces - vue.cartItemCount(a.id);
                second = b.spaces - vue.cartItemCount(b.id);
            }

            if (order === "Ascending") {
                if (first > second) return 1;
                if (first < second) return -1;
            }

            if (order === "Descending") {
                if (first > second) return -1;
                if (first < second) return 1;
            }

            return 0;
        }

        return lessons.sort(compare);
    }
    
  },


  methods: {
     async submitOrder() {
    if (!this.canCheckout || this.cart.length === 0) {
        return;
    }

    let order = {
        name: this.name,
        phone: this.phone,
        lessonIDs: this.cart,
        spaces: this.cart.length
    };

    let response = await fetch("https://afterschoolbackend-efxo.onrender.com/orders", {
        method: "POST",
        headers: {
            "Content-Type": "application/json"
        },
        body: JSON.stringify(order)
    });

    if (response.ok) {
        for (let lesson of this.lessons) {
    let count = this.cartItemCount(lesson.id);

    if (count > 0) {
        let spaces = lesson.spaces - count;

        let update = await fetch(
            "https://afterschoolbackend-efxo.onrender.com/lessons/" + lesson.id,
            {
                method: "PUT",
                headers: {
                    "Content-Type": "application/json"
                },
                body: JSON.stringify({ spaces: spaces })
            }
        );

        if (!update.ok) {
            alert("Order saved but spaces could not be updated.");
            return;
        }

        lesson.spaces = spaces;
    }
}
this.cart = [];
this.showProduct = true;

alert("Your order has been submitted!");

} else {
    alert("Order submission failed!");
}
},


toggleCheckout() {
    if (this.showProduct) {
        this.showProduct = false;
    } else {
        this.showProduct = true;
    }
},
removeItem(lesson) {
  let index = this.cart.indexOf(lesson.id);

  if (index !== -1) {
    this.cart.splice(index, 1);
  }

  if (this.cart.length === 0) {
    this.showProduct = true;
  }
},
  addItem(lesson) {
    this.cart.push(lesson.id);
  },
  cartItemCount(id) {
    let count = 0;
    for (let i = 0; i < this.cart.length; i++) {
      if (this.cart[i] === id) {
        count++;
      }
    }
    return count;
  },
  canAddToCart(lesson) {
    return this.cartItemCount(lesson.id) < lesson.spaces;
 },

 }
}


</script>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background-color: #f0f8ff;
  color: #123c60;
}

header {
  background-color: #bde5fa;
  color: #123c60;
  padding: 25px 40px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

header h1 {
  font-size: 30px;
}

nav a {
  color: #123c60;
  text-decoration: none;
  margin: 15px;
  font-weight: bold;
}

nav a:hover {
  color: #176ca4;
  text-decoration: underline;
}

main {
  text-align: center;
  padding: 40px 20px;
}

main h2 {
  font-size: 40px;
  color: #123c60;
}

main p {
  font-size: 17px;
}

.sorting {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr 1fr;
  margin: 20px;
  padding: 20px;
  background-color: white;
  border-radius: 12px;
}

.lessons-grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
}

.lesson-card {
  background-color: white;
  margin: 15px;
  padding: 20px;
  border-radius: 15px;
  box-shadow: 0 4px 12px #c9dce8;
}

.lesson-card h3 {
  color: #123c60;
  font-size: 23px;
}

.lesson-card img {
  width: 100%;
  height: 220px;
  object-fit: cover;
  border-radius: 10px;
}

button {
  background-color: #176ca4;
  color: white;
  border: none;
  padding: 12px 20px;
  border-radius: 8px;
  cursor: pointer;
  font-size: 15px;
}

button:hover:not(:disabled) {
  background-color: #123c60;
}

input[type="text"] {
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 8px;
  font-size: 16px;
}

.sorting select {
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 8px;
  font-size: 16px;
  background-color: white;
}

button:disabled {
  background-color: grey;
  cursor: not-allowed;
}


.about-banner {
  background-color: #bde5fa;
  color: #123c60;
  padding: 60px 30px;
  border-radius: 15px;
}

.about-banner h2 {
  font-size: 42px;
}

.about-banner p {
  font-size: 20px;
}

.about-section {
  max-width: 1100px;
  margin: 30px auto;
  padding: 30px;
}

.about-section h2 {
  color: #123c60;
  font-size: 28px;
  margin-top: 40px;
}

.about-section p {
  font-size: 17px;
  line-height: 1.8;
  color: #40566b;
}

.about-grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
}

.about-card {
  background-color: white;
  padding: 25px;
  margin: 15px;
  border-radius: 12px;
  box-shadow: 0 3px 10px #ccc;
}

.about-card h3 {
  color: #176ca4;
}
</style>
  

