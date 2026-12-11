# 03 - EJS Basic

Learn the fundamentals of EJS templating.

## What This Does

- Uses EJS instead of plain HTML
- Passes data from Express to templates
- Shows variables, conditionals, and loops in EJS

## Setup

```bash
npm install
```

## Run

```bash
npm start
```

## EJS Syntax

### Output Values
```ejs
<%= variable %>
```

### JavaScript Logic
```ejs
<% if (condition) { %>
  <p>Show this</p>
<% } %>
```

### Loops
```ejs
<% array.forEach(item => { %>
  <li><%= item %></li>
<% }); %>
```

## File Structure

```
03-ejs-basic/
├── app.js
├── package.json
└── views/
    ├── home.ejs
    └── about.ejs
```

## Key Concepts

1. **Set view engine**: `app.set('view engine', 'ejs')`
2. **Render template**: `res.render('home', { data })`
3. **Access data**: `<%= variableName %>`

## Try It

1. Change the `student` name in `app.js`
2. Modify the grade to see different messages
3. Add more features to the array
4. Create a new template file and route

## Reflection

1. I learned that a server could communicate with an HTML page and behaves as the sort of 'back-end' of a website.
2. In a JavaScript file, you cannot inherently use the HTML language but you can manipulate the data behind each variable on the EJS file whichs acts as the front-end of the website.
3. There wasn't as much of a challenge other than learning the concept itself.
4. If it's often, then it should be done on the template itself.
