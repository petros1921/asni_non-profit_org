<template>
  <div class="home">
    <!-- Hero Section -->
    <section class="hero">
      <div class="hero-overlay"></div>
      <div class="hero-content">
        <h1>Empowering Ethiopian Public Schools</h1>
        <p>
          Asni is dedicated to improving education by providing resources, 
          infrastructure, and support for schools across Ethiopia.
        </p>
        <div class="hero-button">
          <button @click="goToDonate">Donate Now</button>
        </div>
      </div>
    </section>

    <!-- Mission Section -->
    <section class="mission">
      <h2>Our Mission</h2>
      <div class="section-content">
        <img src="https://images.unsplash.com/photo-1523240795612-9a054b0db644?auto=format&fit=crop&w=800&q=80" alt="Our Mission">
        <p>
          We believe every child deserves access to quality education. Through community 
          support, we aim to equip schools with the tools they need for students to thrive. 
          Our programs focus on infrastructure, teacher training, and supplying essential 
          learning materials.
        </p>
      </div>
    </section>

    <!-- Impact Section -->
    <section class="impact">
      <h2>Your Impact</h2>
      <div class="section-content reverse">
        <img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?auto=format&fit=crop&w=800&q=80" alt="Your Impact">
        <p>
          Every contribution helps provide books, desks, uniforms, and training for teachers. 
          Together, we can change lives. A single donation can transform an entire classroom, 
          giving children the opportunity to dream bigger.
        </p>
      </div>
    </section>

    <!-- Help Section -->
    <section class="help">
      <h2>How You Can Help</h2>
      <div class="help-cards">
        <div class="card">
          <span class="icon">💝</span>
          <h3>Donate</h3>
          <p>Your generosity fuels our mission and makes education possible for hundreds of children.</p>
        </div>
        <div class="card">
          <span class="icon">🤝</span>
          <h3>Volunteer</h3>
          <p>Join our initiatives on the ground and see firsthand the difference you can make.</p>
        </div>
        <div class="card">
          <span class="icon">📢</span>
          <h3>Spread the Word</h3>
          <p>Share our cause with friends and family to amplify the impact of every effort.</p>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: "HomePage",
  methods: {
    goToDonate() {
      this.$router.push('/donate');
    },
  },
};
</script>

