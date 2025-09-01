<template>
  <div class="donate">
    <h1>Support Ethiopian Public Schools</h1>
    <p class="intro">
      Your contribution helps us provide books, supplies, and better learning environments for children in Ethiopia.
    </p>

    <div class="donation-options">
      <h2>Choose an amount</h2>
      <div class="amount-buttons">
        <button 
          v-for="amount in presetAmounts" 
          :key="amount" 
          :class="{ selected: form.amount === amount }"
          @click="form.amount = amount">
          ${{ amount }}
        </button>
        <input 
          type="number" 
          placeholder="Custom amount" 
          v-model.number="form.amount" 
          min="1" />
      </div>
    </div>

    <form @submit.prevent="donate" class="donation-form">
      <div class="form-group">
        <label for="name">Full Name</label>
        <input type="text" id="name" v-model="form.name" required />
      </div>

      <div class="form-group">
        <label for="email">Email Address</label>
        <input type="email" id="email" v-model="form.email" required />
      </div>

      <button type="submit">Donate Now</button>
    </form>
  </div>
</template>

<script>
export default {
  name: "DonatePage",
  data() {
    return {
      presetAmounts: [10, 25, 50, 100],
      form: {
        name: "",
        email: "",
        amount: 25,
      },
    };
  },
  methods: {
    donate() {
      console.log("Donation data:", this.form);
      alert(`Thank you, ${this.form.name}, for donating $${this.form.amount}!`);
      this.form.name = "";
      this.form.email = "";
      this.form.amount = 25;
    },
  },
};
</script>

<style>
.donate {
  padding: 1rem;
  max-width: 600px;
  margin: auto;
}

.intro {
  margin-bottom: 1.5rem;
  color: #555;
}

.donation-options {
  margin-bottom: 1.5rem;
}

.amount-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.amount-buttons button {
  background-color: #004d40;
  color: white;
  border: none;
  padding: 0.6rem 1rem;
  cursor: pointer;
  border-radius: 5px;
}

.amount-buttons button.selected {
  background-color: #00695c;
}

.amount-buttons input {
  padding: 0.6rem;
  border: 1px solid #ccc;
  border-radius: 5px;
}

.form-group {
  margin-bottom: 1rem;
}

label {
  display: block;
  font-weight: bold;
  margin-bottom: 0.3rem;
}

input {
  width: 100%;
  padding: 0.6rem;
  border: 1px solid #ccc;
  border-radius: 5px;
}

button[type="submit"] {
  background-color: #004d40;
  color: white;
  border: none;
  padding: 0.7rem 1.2rem;
  cursor: pointer;
  border-radius: 5px;
}

button[type="submit"]:hover {
  background-color: #00695c;
}
</style>
