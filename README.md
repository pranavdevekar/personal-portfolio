
:root {
  --bg: #0f172a;
  --bg-soft: #111c33;
  --text: #f8fafc;
  --muted: #94a3b8;
  --primary: #7c3aed;
  --primary-2: #a78bfa;
  --accent: #06b6d4;
  --border: rgba(148, 163, 184, 0.18);
  --shadow: 0 20px 50px rgba(0, 0, 0, 0.25);
  --radius: 24px;
  --container: 1200px;
}

* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
  background: linear-gradient(135deg, var(--bg) 0%, var(--bg-soft) 100%);
  color: var(--text);
  line-height: 1.6;
}

img {
  max-width: 100%;
  display: block;
}

a {
  color: inherit;
  text-decoration: none;
}

.container {
  width: min(var(--container), calc(100% - 2rem));
  margin: 0 auto;
}

/* Navigation */

header {
  position: sticky;
  top: 0;
  z-index: 50;
  backdrop-filter: blur(14px);
  background: rgba(15, 23, 42, 0.7);
  border-bottom: 1px solid var(--border);
}

.nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  min-height: 70px;
}

.brand {
  font-size: 1.2rem;
  font-weight: 800;
  letter-spacing: 0.05em;
}

.brand span {
  color: var(--primary-2);
}

.nav-links {
  display: flex;
  gap: 1.5rem;
  align-items: center;
  flex-wrap: wrap;
}

.nav-links a {
  color: var(--muted);
  transition: color 0.2s ease;
  font-weight: 600;
}

.nav-links a:hover {
  color: var(--text);
}

.nav-links .btn {
  margin-left: 0.5rem;
}

/* Buttons */

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.9rem 1.5rem;
  border-radius: 999px;
  border: 1px solid transparent;
  background: linear-gradient(135deg, var(--primary), var(--accent));
  color: white;
  font-weight: 700;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
  box-shadow: var(--shadow);
  cursor: pointer;
}

.btn:hover {
  transform: translateY(-2px);
}

.btn.secondary {
  background: transparent;
  border-color: var(--border);
  box-shadow: none;
}

/* Sections */

section {
  padding: 5.5rem 0;
}

/* Hero Section */

.hero {
  min-height: 90vh;
  display: flex;
  align-items: center;
  padding-top: 4rem;
}

.hero-grid {
  display: grid;
  grid-template-columns: 1.3fr 0.7fr;
  align-items: center;
  gap: 3rem;
}

.eyebrow {
  display: inline-block;
  padding: 0.45rem 0.9rem;
  background: rgba(124, 58, 237, 0.12);
  border: 1px solid rgba(124, 58, 237, 0.3);
  border-radius: 999px;
  color: #d8c3ff;
  font-size: 0.8rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  margin-bottom: 1.2rem;
}

h1 {
  font-size: clamp(2.8rem, 5vw, 5rem);
  line-height: 1.04;
  margin: 0 0 1rem;
  letter-spacing: -0.05em;
}

.gradient-text {
  background: linear-gradient(
    135deg,
    #c4b5fd 0%,
    #67e8f9 50%,
    #86efac 100%
  );
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.lead {
  max-width: 640px;
  color: var(--muted);
  font-size: 1.08rem;
  margin-bottom: 2rem;
}

.hero-actions {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
  margin-bottom: 2rem;
}

/* Social Links */

.socials {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.socials a {
  width: 42px;
  height: 42px;
  border-radius: 50%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid var(--border);
  color: var(--text);
  font-weight: 700;
  transition: transform 0.2s ease, border-color 0.2s ease;
}

.socials a:hover {
  transform: translateY(-2px);
  border-color: rgba(124, 58, 237, 0.4);
}

/* Profile Card */

.profile-card {
  position: relative;
  background: linear-gradient(
    180deg,
    rgba(255, 255, 255, 0.04),
    rgba(255, 255, 255, 0.01)
  );
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 1rem;
  box-shadow: var(--shadow);
}

.profile-photo {
  position: relative;
  border-radius: 22px;
  overflow: hidden;
  min-height: 520px;
  background:
    linear-gradient(
      135deg,
      rgba(124, 58, 237, 0.3),
      rgba(56, 189, 248, 0.2)
    ),
    #172033;
  border: 1px solid rgba(255, 255, 255, 0.08);
}

.profile-photo::before {
  content: "";
  position: absolute;
  inset: 20px;
  border-radius: 18px;
  background:
    radial-gradient(
      circle at 50% 20%,
      rgba(255, 255, 255, 0.15),
      rgba(255, 255, 255, 0.02) 35%,
      transparent 55%
    ),
    linear-gradient(
      180deg,
      rgba(15, 23, 42, 0.2),
      rgba(15, 23, 42, 0.8)
    );
  border: 1px solid rgba(255, 255, 255, 0.06);
}

.profile-badge {
  position: absolute;
  bottom: 20px;
  left: 20px;
  right: 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  padding: 1rem 1.1rem;
  border-radius: 16px;
  background: rgba(15, 23, 42, 0.7);
  border: 1px solid rgba(148, 163, 184, 0.12);
  backdrop-filter: blur(8px);
}

.badge-title {
  font-size: 0.72rem;
  color: var(--muted);
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-weight: 700;
}

.badge-text {
  color: var(--text);
  font-size: 1rem;
  font-weight: 700;
}

/* Responsive Design */

@media (max-width: 900px) {
  .hero-grid {
    grid-template-columns: 1fr;
    gap: 2.5rem;
  }

  .hero {
    min-height: auto;
    padding: 5rem 0;
  }

  .profile-card {
    max-width: 500px;
    width: 100%;
    margin: 0 auto;
  }

  .profile-photo {
    min-height: 420px;
  }
}

@media (max-width: 600px) {
  .nav {
    flex-direction: column;
    justify-content: center;
    gap: 1rem;
    padding: 1rem 0;
  }

  .nav-links {
    justify-content: center;
    gap: 0.8rem;
    font-size: 0.85rem;
  }

  .nav-links .btn {
    margin-left: 0;
  }

  section {
    padding: 3.5rem 0;
  }

  .hero {
    padding: 3rem 0;
  }

  h1 {
    font-size: clamp(2.5rem, 11vw, 3.5rem);
  }

  .lead {
    font-size: 1rem;
  }

  .hero-actions {
    flex-direction: column;
    align-items: stretch;
  }

  .hero-actions .btn {
    width: 100%;
  }

  .profile-photo {
    min-height: 350px;
  }

  .profile-badge {
    left: 12px;
    right: 12px;
    bottom: 12px;
    padding: 0.8rem;
  }
}

/* Accessibility */

@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }

  *,
  *::before,
  *::after {
    transition-duration: 0.01ms !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
  }
}
