<template>
  <section class="contact">
    <div class="contact-header">
      <h1>Contact Us</h1>
      <p>
        Have questions, ideas, or want to get involved? We’d love to hear from you.
        Fill out the form below or reach us through our contact details.
      </p>
    </div>

    <div class="contact-container">
      <!-- Contact Form -->
      <form class="contact-form" @submit.prevent="submitForm">
        <div class="form-group">
          <input type="text" v-model="form.name" required />
          <label>Full Name</label>
        </div>

        <div class="form-group">
          <input type="email" v-model="form.email" required />
          <label>Email Address</label>
        </div>

        <div class="form-group">
          <textarea v-model="form.message" rows="5" required></textarea>
          <label>Message</label>
        </div>

        <button type="submit">Send Message</button>
      </form>

      <!-- Contact Info -->
      <div class="contact-info">
        <h3>Get in Touch</h3>
        <p><i class="fas fa-map-marker-alt"></i> Addis Ababa, Ethiopia</p>
        <p><i class="fas fa-envelope"></i> info@asni.org</p>
        <p><i class="fas fa-phone"></i> +251 900 000 000</p>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: "ContactPage",
  data() {
    return {
      form: {
        name: "",
        email: "",
        message: "",
      },
    };
  },
  methods: {
    submitForm() {
      alert("✅ Thank you for contacting us! We’ll get back to you soon.");
      this.form = { name: "", email: "", message: "" };
    },
  },
};
</script>


