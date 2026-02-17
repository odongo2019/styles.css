/* Global Styles */
* {
  box-sizing: border-box;
}

body {
  font-family: Arial, Helvetica, sans-serif;
  margin: 0;
  padding: 0;
  background-color: #f5f7fa;
  color: #333;
  line-height: 1.6;
}

/* Header & Navigation */
header {
  background-color: #1f2933;
  color: #ffffff;
  padding: 1.5rem;
  text-align: center;
}

nav ul {
  list-style: none;
  padding: 0;
  display: flex;
  justify-content: center;
  gap: 1.5rem;
}

nav a {
  color: #ffffff;
  text-decoration: none;
  font-weight: bold;
}

nav a:hover,
nav a:focus {
  text-decoration: underline;
}

/* Sections */
section {
  padding: 2rem;
  max-width: 1000px;
  margin: auto;
}

/* Projects */
#projects article {
  background-color: #ffffff;
  padding: 1rem;
  margin-bottom: 1.5rem;
  border-radius: 6px;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

#projects img {
  max-width: 100%;
  height: auto;
  border-radius: 4px;
}

/* Skills */
#skills ul {
  list-style: none;
  padding: 0;
}

#skills li::before {
  content: "✔ ";
  color: #2563eb;
}

/* Contact Form */
form {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

input,
textarea {
  padding: 0.5rem;
  border: 1px solid #ccc;
  border-radius: 4px;
}

button {
  background-color: #2563eb;
  color: #ffffff;
  border: none;
  padding: 0.75rem;
  cursor: pointer;
  border-radius: 4px;
}

button:hover,
button:focus {
  background-color: #1d4ed8;
}

/* Responsive Design */
@media (max-width: 768px) {
  nav ul {
    flex-direction: column;
    align-items: center;
  }

  section {
    padding: 1.25rem;
  }
}
