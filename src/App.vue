<template>
  <div class="website">

    <header>
      <h1>AfterSchool</h1>

      <nav>
        
        <a href="#home" v-on:click="showProduct = true">Home</a>

        <a href="#classes" v-on:click="showProduct = true">Classes</a>

        <a href="#about" v-on:click="showProduct = true">About</a>

        <button v-on:click="toggleCheckout"
        v-bind:disabled="cart.length === 0">
        Basket ({{ cart.length }})
</button>
      
      </nav>
    </header>

     <main v-if="showProduct" id="home">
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
          <h2 id="about">About Us</h2>
             <p>AfterSchool provides a range of educational and recreational activities for students. Students can browse lessons, compare
              prices and locations, and book available spaces online.</p>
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
  background-color: #f4f6f9;
}

header {
  background-color: #243b55;
  color: white;
  padding: 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

nav a {
  color: white;
  text-decoration: none;
  margin: 10px;
}

main {
  text-align: center;
  padding: 40px 20px;
}
  .sorting {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr 1fr;

}
.lessons-grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
}

.lesson-card {
  background: white;
  margin: 15px;
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 3px 10px #ccc;
}

.lesson-card img {
  width: 100%;
  height: 180px;
  object-fit: cover;
  border-radius: 8px;
}

button {
  background-color: #243b55;
  color: white;
  border: none;
  padding: 12px 20px;
  border-radius: 6px;
  cursor: pointer;
}
input[type="text"] {
  padding: 10px;
  border: 1px solid grey;
  border-radius: 5px;
  font-size: 16px;
}
.sorting select {
  padding: 10px;
  border: 1px solid grey;
  border-radius: 5px;
  font-size: 16px;
  background-color: white;
}

button:disabled {
  background-color: grey;
  cursor: not-allowed;
}

</style>
  

