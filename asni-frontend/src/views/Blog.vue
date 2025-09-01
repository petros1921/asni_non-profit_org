<template>
  <div class="blog">
    <h1>Our Blog</h1>
    <p class="intro">
      Read the latest updates, success stories, and news about education in Ethiopia.
    </p>

    <div class="blog-list">
      <div
        class="blog-post"
        v-for="post in posts"
        :key="post.id"
        @click="viewPost(post.id)"
      >
        <img :src="post.image" :alt="post.title" />
        <div class="blog-content">
          <h2>{{ post.title }}</h2>
          <small>{{ post.date }}</small>
          <p>{{ post.excerpt }}</p>
          <span class="read-more">Read More →</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "BlogPage",
  data() {
    return {
      posts: [
        {
          id: 1,
          title: "Building New Classrooms in Rural Ethiopia",
          date: "2025-08-01",
          excerpt:
            "Thanks to your donations, we have successfully built two new classrooms in the Oromia region...",
          image:
            "https://images.unsplash.com/photo-1609871674037-bde05cdb6d1f?auto=format&fit=crop&w=800&q=80",
        },
        {
          id: 2,
          title: "Teacher Training Program Launched",
          date: "2025-07-20",
          excerpt:
            "We’ve started our teacher training program to equip educators with modern teaching skills...",
          image:
            "https://images.unsplash.com/photo-1529078155058-5d716f45d604?auto=format&fit=crop&w=800&q=80",
        },
        {
          id: 3,
          title: "Providing School Supplies to 500 Students",
          date: "2025-07-05",
          excerpt:
            "From books to uniforms, our latest initiative gave hope to hundreds of children...",
          image:
            "https://images.unsplash.com/photo-1523580846011-d3a5bc25702b?auto=format&fit=crop&w=800&q=80",
        },
        {
          id: 4,
          title: "Empowering Girls Through Education",
          date: "2025-06-28",
          excerpt:
            "We’re focused on breaking barriers and supporting young girls in rural communities...",
          image:
            "https://images.unsplash.com/photo-1509062522246-3755977927d7?auto=format&fit=crop&w=800&q=80",
        },
        {
          id: 5,
          title: "Volunteers Making a Difference",
          date: "2025-06-15",
          excerpt:
            "Meet the dedicated individuals who spend their time uplifting schools and communities...",
          image:
            "https://images.unsplash.com/photo-1531482615713-2afd69097998?auto=format&fit=crop&w=800&q=80",
        },
        {
          id: 6,
          title: "Launching Digital Classrooms",
          date: "2025-05-30",
          excerpt:
            "Technology is opening new opportunities for learning, even in the most remote villages...",
          image:
            "https://images.unsplash.com/photo-1588072432836-e10032774350?auto=format&fit=crop&w=800&q=80",
        },
        {
          id: 7,
          title: "Celebrating Teachers’ Day in Ethiopia",
          date: "2025-05-10",
          excerpt:
            "Honoring the educators who dedicate their lives to shaping the next generation...",
          image:
            "https://images.unsplash.com/photo-1523240795612-9a054b0db644?auto=format&fit=crop&w=800&q=80",
        },
        {
          id: 8,
          title: "How Clean Water Improves Learning",
          date: "2025-04-25",
          excerpt:
            "Access to clean water has a direct impact on school attendance and performance...",
          image:
            "https://images.unsplash.com/photo-1549887534-3db1bd59dcca?auto=format&fit=crop&w=800&q=80",
        },
        {
          id: 9,
          title: "Scholarship Program Expands Nationwide",
          date: "2025-04-05",
          excerpt:
            "Our scholarship initiative is now reaching more students across multiple regions...",
          image:
            "https://images.unsplash.com/photo-1522202176988-66273c2fd55f?auto=format&fit=crop&w=800&q=80",
        },
        {
          id: 10,
          title: "Community Efforts Building Better Schools",
          date: "2025-03-22",
          excerpt:
            "Villagers and donors joined hands to construct a new learning facility...",
          image:
            "https://images.unsplash.com/photo-1523580494863-6f3031224c94?auto=format&fit=crop&w=800&q=80",
        },
        {
          id: 11,
          title: "Art and Creativity in the Classroom",
          date: "2025-03-05",
          excerpt:
            "Promoting creative subjects to inspire innovation and self-expression among students...",
          image:
            "https://images.unsplash.com/photo-1509062523544-9cf5963e6fdc?auto=format&fit=crop&w=800&q=80",
        },
        {
          id: 12,
          title: "Nutrition Programs for Healthy Minds",
          date: "2025-02-20",
          excerpt:
            "School meals are ensuring children stay focused and energized throughout the day...",
          image:
            "https://images.unsplash.com/photo-1523580846011-d3a5bc25702b?auto=format&fit=crop&w=800&q=80",
        },
      ],
    };
  },
  methods: {
    viewPost(id) {
      alert(`This will open blog post #${id} soon!`);
      // Later: this.$router.push(`/blog/${id}`);
    },
  },
};
</script>

<style>
.blog {
  padding: 2.5rem;
  background: #f9fafb;
}

.blog h1 {
  text-align: center;
  font-size: 2.8rem;
  font-weight: 700;
  color: #004d40;
  margin-bottom: 0.8rem;
}

.intro {
  text-align: center;
  max-width: 750px;
  margin: 0 auto 2.5rem;
  color: #555;
  font-size: 1.15rem;
  line-height: 1.6;
}

.blog-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 2rem;
}

.blog-post {
  background: white;
  border-radius: 14px;
  overflow: hidden;
  box-shadow: 0 6px 22px rgba(0, 0, 0, 0.06);
  cursor: pointer;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  opacity: 0;
  animation: fadeIn 0.8s forwards;
}

.blog-post:hover {
  transform: translateY(-7px);
  box-shadow: 0 10px 28px rgba(0, 0, 0, 0.12);
}

.blog-post img {
  width: 100%;
  height: 210px;
  object-fit: cover;
}

.blog-content {
  padding: 1.4rem;
}

.blog-content h2 {
  color: #004d40;
  font-size: 1.45rem;
  margin-bottom: 0.4rem;
  font-weight: 600;
}

.blog-content small {
  display: block;
  margin-bottom: 0.8rem;
  color: #888;
  font-size: 0.85rem;
}

.blog-content p {
  color: #555;
  margin-bottom: 1rem;
  line-height: 1.5;
  font-size: 0.95rem;
}

.read-more {
  color: #ff9800;
  font-weight: bold;
  font-size: 0.95rem;
  transition: color 0.3s ease;
}

.blog-post:hover .read-more {
  color: #e68900;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(15px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
