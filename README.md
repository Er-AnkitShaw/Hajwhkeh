
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Simple Interactive Web Page</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #02121a, #08304b);
      color: white;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
    }
    .card {
      background: rgba(255, 255, 255, 0.1);
      padding: 20px;
      border-radius: 12px;
      width: 320px;
      text-align: center;
      box-shadow: 0 0 10px rgba(0,0,0,0.4);
    }
    input[type="text"] {
      width: 80%;
      padding: 8px;
      border: none;
      border-radius: 6px;
      margin-bottom: 10px;
    }
    button {
      padding: 8px 12px;
      border: none;
      background: cyan;
      color: black;
      border-radius: 6px;
      cursor: pointer;
      font-weight: bold;
    }
    ul {
      text-align: left;
      padding: 0;
      list-style: none;
    }
    li {
      background: rgba(255,255,255,0.1);
      margin: 5px 0;
      padding: 6px 10px;
      border-radius: 6px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .done {
      text-decoration: line-through;
      opacity: 0.6;
    }
  </style>
</head>
<body>
  <div class="card">
    <h2>My To-Do List</h2>
    <input type="text" id="taskInput" placeholder="New task..." />
    <button onclick="addTask()">Add</button>
    <ul id="taskList"></ul>
    <button onclick="toggleTheme()">Toggle Theme</button>
  </div>

  <script>
    const list = document.getElementById('taskList');
    let dark = true;

    function addTask() {
      const input = document.getElementById('taskInput');
      const text = input.value.trim();
      if (text === '') return;
      const li = document.createElement('li');
      li.innerHTML = `<span>${text}</span> <button onclick="removeTask(this)">X</button>`;
      li.onclick = () => li.classList.toggle('done');
      list.appendChild(li);
      input.value = '';
    }

    function removeTask(btn) {
      btn.parentElement.remove();
    }

    function toggleTheme() {
      document.body.style.background = dark
        ? 'linear-gradient(135deg, #f0f9ff, #fff)'
        : 'linear-gradient(135deg, #02121a, #08304b)';
      document.body.style.color = dark ? 'black' : 'white';
      dark = !dark;
    }
  </script>
</body>
</html>
