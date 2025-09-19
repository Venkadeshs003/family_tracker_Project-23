![Adding family member](./screenshots/Adding%20family%20member.gif)
![Adding visited country](./screenshots/Adding%20visited%20country.png)
![Over view of the source code ](./screenshots/Over%20view%20of%20the%20source%20code%20.gif)
![Successfully linking the database ](./screenshots/Successfully%20linking%20the%20database%20.gif)

# 🌍 Family Travel Tracker

A full-stack project built with **Node.js, Express, EJS, and PostgreSQL** to keep track of countries visited by different family members.

## 🚀 Features
- Add countries visited by family members.
- Store data in **PostgreSQL** database.
- View total countries visited.
- Error handling for invalid country names.
- Clean and simple UI with EJS templates.

## 🛠️ Tech Stack
- **Backend:** Node.js, Express
- **Database:** PostgreSQL
- **Frontend:** EJS, CSS
- **Other:** Body-parser

## 📸 Screenshots
(Add a screenshot of the homepage and add-country form)

## ⚙️ Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/Venkadeshs003/family_tracker_Project-23.git

   Install dependencies:

npm install


Setup PostgreSQL Database:

Create a database world

Create tables:

CREATE TABLE countries (
  id SERIAL PRIMARY KEY,
  country_name TEXT NOT NULL,
  country_code VARCHAR(5) NOT NULL
);

CREATE TABLE visited_countries (
  id SERIAL PRIMARY KEY,
  country_code VARCHAR(5) REFERENCES countries(country_code)
);


Insert sample data into countries.

Start the server:

node index.js


Open http://localhost:3000

Project Structure:

Family-Travel-Tracker/
│
├── public/                # static assets (css, images if any)
│   └── style.css
├── views/                 # EJS templates
│   └── index.ejs
├── index.js               # main server file
├── package.json           # dependencies
├── package-lock.json
├── README.md              # project description
├── .gitignore             # ignore node_modules etc.