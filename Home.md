Welcome to the Chatapp wiki!
### Student Project Guide: Build a WhatsApp-Like Real-Time Chat Application from Scratch

Beginner-friendly practical project | Windows 11 | React | Node.js | Socket.IO

![Browse thousands of Whatsapp Screen images for design inspiration | Dribbble](https://images.openai.com/static-rsc-4/HQEgPtnZmgQ6UKOcNMPVp7-ruW3g9vpsSu1OB5TjiGIwsejIAwnBHK6KH7_3jqFNwsNLZGsKwTdeV8bP_7PapRAE-Xk9jugH2Z9W2XpFH0YUmCC7K7yPepWVMB96qh8swOkjqx3Ed4muZnkL2ruKMXWUflxK3EoUfNihLAyfiotSZexYd5SIuJdc1PJI8zDE?purpose=fullsize)

This guide is designed as a practical assignment that you can hand directly to a college student.

The student should be able to start with a fresh Windows 11 laptop, install all the necessary software, write the code, run the application, and test real-time messaging using two browsers on the same laptop.

No previous experience with real-time application development is required. Basic computer operation and willingness to learn JavaScript will be helpful.

### Project overview

Project title: Development of a Web-Based Real-Time Messaging Application

Project objective: To understand how two or more users can exchange messages instantly through a web application using client-server architecture and WebSocket-based communication.

Expected final result

Browser 1

Student A

Browser 2

Student B

Real-time communication

Node.js + Socket.IO Server

Running on the student's own laptop

### What the student will learn

* Installing and configuring a development environment.

* Understanding frontend and backend development.

* Creating a React web application.

* Building a Node.js web server.

* Understanding Socket.IO and real-time communication.

* Connecting multiple browser sessions.

* Testing a client-server application.

* Understanding how to host an application on a personal laptop.

### Technologies used

| Technology                     | Purpose                 |
| ------------------------------ | ----------------------- |
| HTML                           | Webpage structure       |
| CSS                            | Application design      |
| JavaScript                     | Application programming |
| React.js                       | Frontend framework      |
| Node.js                        | Backend runtime         |
| Express.js                     | Web server              |
| Socket.IO                      | Real-time messaging     |
| Visual Studio Code             | Code editor             |
| Google Chrome / Microsoft Edge | Testing                 |

All the above tools can be used free of charge for this project.

### Part 1 — Software installation

### Step 1. Install Visual Studio Code

![Developer studio Icons, Logos, Symbols – Free Download PNG, SVG](https://images.openai.com/static-rsc-4/Flj5o5xyREm38emG52ZYS8TrEOsx-Dgd8GmwYvSouvtSuW7ZBGQBBFVnuyMOgvu5aJ_4p9QvYyQTMLmwUSGPhBJSV-VZwlBwo6bRkzxGvjZwUV4bbcBq0iqBoKMyn5iHnWr-RQxUVLCn-OGNkIfdtDD6lG8SHWEDcSN0csOKjw7EdlaCnIrkYgxYopoYgJNQ?purpose=fullsize)

Visual Studio Code (VS Code)

A free code editor used to write and manage the application.

[Official download website](https://code.visualstudio.com/Download?utm_source=chatgpt.com)

Installation instructions:

* Open the download website.

* Select Windows.

* Download the Windows installer.

* Double-click the downloaded file.

* Accept the licence agreement.

* Select the default installation options.

* If available, select these additional options:

    * Add to PATH.

    * Add Open with Code action.

    * Register Code as an editor.

* Complete installation.

Open Visual Studio Code after installation.

### Step 2. Install Node.js

![swz22 (John Kim) · GitHub](https://images.openai.com/static-rsc-4/VMUzBh2ZN8_k8067irTeqLViPX3uzfCmCA0E4Th59QlcnaImnk5YD-7zCcQFpPePGScLOwCfxizXlsQ1gdUl9fVlQvlKlYBzhWCWbDLvM81csajIu9AA_Yau2Es9JPylsanpiYPzlbEYuY7gi0DpoBT7Q41BrSHdOOoDjcy-kFsYpkGDA9c1EocAg8msZikC?purpose=fullsize)

Node.js LTS

Required to execute JavaScript outside the browser and run the backend server.

[Official Node.js download](https://nodejs.org/en/download?utm_source=chatgpt.com)

Installation instructions:

* Visit the official Node.js website.

* Select the Windows installer.

* Choose the latest LTS release.

* Download the Windows `.msi` installer.

* Run the installer.

* Accept the licence agreement.

* Keep the default installation settings.

* Make sure npm package manager is included.

* Complete the installation.

Node.js includes npm, which we will use to install React, Express and Socket.IO.

### Step 3. Verify installations

Open Windows PowerShell.

To open PowerShell:

* Press the Windows key.

* Type `PowerShell`.

* Select Windows PowerShell.

Execute the following commands individually:

```powershell
node -v
```

```powershell
npm -v
```

You should receive version numbers similar to:

```text
v22.x.x
10.x.x
```

The exact version numbers may differ depending on the installed LTS release.

If both commands display version numbers, Node.js and npm are installed correctly.

If PowerShell says that the commands are not recognized, close and reopen PowerShell. If the problem persists, check the Node.js installation and Windows PATH configuration.

### Step 4. Install a browser

Install or use the following browsers:

* Google Chrome: [Download Chrome](https://www.google.com/chrome/?utm_source=chatgpt.com)

* Microsoft Edge: Usually already installed in Windows 11.

We will use these two browsers to simulate two different users.

### Part 2 — Create the project

### Step 5. Create the project folder

Open PowerShell and execute:

```powershell
mkdir C:\MyWhatsApp
cd C:\MyWhatsApp
```

Create two folders:

```powershell
mkdir server
mkdir client
```

Your project directory will now look like this:

```text
C:\
 └── MyWhatsApp
      │
      ├── server
      │
      └── client
```

The `server` folder will contain backend code.

The `client` folder will contain frontend code.

### Step 6. Open the project in VS Code

In PowerShell, execute:

```powershell
cd C:\MyWhatsApp
code .
```

VS Code should open the project.

If `code .` doesn't work, open VS Code manually and choose:

File → Open Folder → `C:\MyWhatsApp`

### Part 3 — Develop the backend

### Step 7. Initialize the Node.js backend

Open a new PowerShell terminal in VS Code.

Select:

Terminal → New Terminal

Execute:

```powershell
cd C:\MyWhatsApp\server
```

Initialize the Node.js project:

```powershell
npm init -y
```

This creates:

```text
server
 └── package.json
```

The `package.json` file stores project information and dependencies.

### Step 8. Install backend packages

Execute:

```powershell
npm install express socket.io cors
```

Three packages will be installed.

| Package   | Purpose                         |
| --------- | ------------------------------- |
| Express   | Creates the web server          |
| Socket.IO | Handles real-time communication |
| CORS      | Configures cross-origin access  |

Wait until npm completes the installation.

### Step 9. Create the backend program

Inside the `server` folder:

* Right-click the folder in VS Code.

* Select New File.

* Name it `server.js`.

Paste the following code.

```javascript

const express = require("express");
const http = require("http");
const { Server } = require("socket.io");
const cors = require("cors");

const app = express();
const server = http.createServer(app);

app.use(cors());
app.use(express.json());

const io = new Server(server, {
  cors: {
    origin: "*",
    methods: ["GET", "POST"]
  }
});

// Test endpoint
app.get("/", (req, res) => {
  res.send("My WhatsApp Server is Running!");
});

// Real-time connections
io.on("connection", (socket) => {
  console.log("A user connected:", socket.id);

  // Receive message from a browser
  socket.on("send_message", (data) => {
    if (!data || typeof data.text !== "string") return;

    console.log("Received:", data);

    // Broadcast message to connected browsers
    io.emit("receive_message", data);
  });

  // Handle user disconnection
  socket.on("disconnect", () => {
    console.log("User disconnected:", socket.id);
  });
});

// Start server
server.listen(3000, "0.0.0.0", () => {
  console.log("Server running at http://localhost:3000");
});
```

Save the file using `Ctrl + S`.

### Step 10. Start the backend server

In the VS Code terminal:

```powershell
node server.js
```

Expected output:

```text
Server running at http://localhost:3000
```

Open Chrome and enter:

`http://localhost:3000`

Expected browser output:

```text
My WhatsApp Server is Running!
```

Backend completed

The backend is now running on the laptop.

Do not close this terminal. The server must remain running while testing the application.

### Part 4 — Develop the frontend

### Step 11. Create the React application

Open another terminal in VS Code.

Execute:

```powershell
cd C:\MyWhatsApp\client
```

Create a React application using Vite:

```powershell
npm create vite@latest . -- --template react
```

If asked to confirm installing a package, enter `y`.

Then execute:

```powershell
npm install
```

Install the Socket.IO client:

```powershell
npm install socket.io-client
```

The React project is now ready.

### Step 12. Configure the Vite development server

Inside the `client` folder, locate:

`vite.config.js`

Replace its contents with:

```javascript

import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],

  server: {
    proxy: {
      "/socket.io": {
        target: "http://localhost:3000",
        ws: true
      }
    }
  }
});
```

Why are we doing this?

React runs on port 5173, while our Node.js backend runs on port 3000.

The Vite proxy forwards Socket.IO requests to the backend, allowing the browser to establish the real-time connection.

### Step 13. Create the messaging interface

Open:

`client/src/App.jsx`

Delete the existing contents and replace them with:

```jsx

import { useEffect, useState } from "react";
import { io } from "socket.io-client";
import "./App.css";

// Connect to the backend through the Vite proxy
const socket = io();

function App() {

  const [username, setUsername] = useState("Student A");
  const [message, setMessage] = useState("");
  const [messages, setMessages] = useState([]);

  // Listen for incoming messages
  useEffect(() => {

    socket.on("receive_message", (data) => {
      setMessages((previous) => [...previous, data]);
    });

    return () => {
      socket.off("receive_message");
    };

  }, []);

  // Send message
  const sendMessage = (e) => {

    e.preventDefault();

    if (!message.trim()) return;

    const messageData = {
      username: username,
      text: message,
      time: new Date().toLocaleTimeString()
    };

    socket.emit("send_message", messageData);

    setMessage("");
  };

  return (

    <div className="chat-container">

      <header>
        <h2>My WhatsApp</h2>
        <p>Real-Time Messaging Application</p>
      </header>

      <div className="user-section">
        <label>Your Name:</label>

        <input
          value={username}
          onChange={(e) => setUsername(e.target.value)}
        />
      </div>

      <main className="messages">

        {messages.map((msg, index) => (

          <div className="message" key={index}>

            <strong>{msg.username}</strong>

            <p>{msg.text}</p>

            <small>{msg.time}</small>

          </div>

        ))}

      </main>

      <form onSubmit={sendMessage}>

        <input
          type="text"
          value={message}
          onChange={(e) => setMessage(e.target.value)}
          placeholder="Type a message..."
        />

        <button type="submit">
          Send
        </button>

      </form>

    </div>
  );
}

export default App;
```

Save the file.

### Step 14. Design the chat interface using CSS

Open:

`client/src/App.css`

Replace the contents with:

```css

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #e5ddd5;
}

.chat-container {
  max-width: 650px;
  height: 90vh;
  margin: 5vh auto;
  background: white;
  display: flex;
  flex-direction: column;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 15px rgba(0,0,0,0.15);
}

header {
  background: #075e54;
  color: white;
  padding: 15px;
}

header h2 {
  margin: 0;
}

header p {
  margin-bottom: 0;
  font-size: 12px;
}

.user-section {
  padding: 10px;
  display: flex;
  align-items: center;
  gap: 10px;
  background: #f5f5f5;
}

.user-section input {
  flex: 1;
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 5px;
}

.messages {
  flex: 1;
  padding: 15px;
  overflow-y: auto;
}

.message {
  background: #dcf8c6;
  padding: 10px;
  margin-bottom: 12px;
  border-radius: 8px;
  max-width: 80%;
  margin-left: auto;
  overflow-wrap: anywhere;
}

.message p {
  margin: 6px 0;
}

.message small {
  font-size: 10px;
  color: #555;
}

form {
  display: flex;
  padding: 12px;
  gap: 10px;
  border-top: 1px solid #eee;
}

form input {
  flex: 1;
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 20px;
  outline: none;
}

form button {
  background: #075e54;
  color: white;
  border: none;
  padding: 12px 22px;
  border-radius: 20px;
  cursor: pointer;
}

form button:hover {
  background: #128c7e;
}

@media (max-width: 700px) {
  .chat-container {
    height: 100vh;
    margin: 0;
    border-radius: 0;
  }
}
```

### Step 15. Configure the main CSS file

Open:

`client/src/index.css`

Replace its contents with:

```css

html, body, #root {
  width: 100%;
  min-height: 100%;
}

body {
  margin: 0;
}

* {
  box-sizing: border-box;
}
```

This removes the default Vite demonstration styling.

Save all files.

### Part 5 — Run the completed application

### Step 16. Start the frontend

Open a new VS Code terminal.

Execute:

```powershell
cd C:\MyWhatsApp\client
npm run dev
```

Expected output:

```text
VITE ready

Local: http://localhost:5173/
```

The frontend is now running.

### Step 17. Understand the two-terminal arrangement

The application requires two terminals.

Terminal 1: Backend

Must stay running

```powershell
cd C:\MyWhatsApp\server
node server.js
```

Port 3000 — Node.js and Socket.IO

Terminal 2: Frontend

Must stay running

```powershell
cd C:\MyWhatsApp\client
npm run dev
```

Port 5173 — React and Vite

### Step 18. Test using two browsers on the same laptop

This is the most important practical exercise.

Browser 1 — Google Chrome

Open:

`http://localhost:5173`

Change the name to:

`Student A`

Browser 2 — Microsoft Edge

Open:

`http://localhost:5173`

Change the name to:

`Student B`

Now perform this test:

* In Chrome, type `Hello Student B`.

* Click Send.

* Check Microsoft Edge.

* The message should appear immediately.

* Reply from Microsoft Edge with `Hello Student A`.

* Check Chrome.

Expected result: Real-time messaging works

Both browsers are connected to the same Node.js server, and Socket.IO broadcasts each message to both connected browsers.

### Part 6 — Understand how the application works

A college student should understand the working principle, not simply copy and paste code.

### Step 19. Understand the message flow

When Student A sends a message, the following sequence takes place:

* Student A types a message

    The React frontend captures the text.

* React sends the message

    `socket.emit("send_message", messageData)`

* Node.js receives the message

    The backend listens for `send_message`.

* Server broadcasts the message

    `io.emit("receive_message", data)`

* All connected browsers receive it

    Their React interfaces update automatically.

### Important Socket.IO functions

| Function            | Meaning                             |
| ------------------- | ----------------------------------- |
| io()                | Connects browser to server          |
| socket.on()         | Listens for an event                |
| socket.emit()       | Sends an event                      |
| io.emit()           | Broadcasts to all connected clients |
| socket.id           | Identifies a particular connection  |
| socket.disconnect() | Disconnects a client                |

The student should understand these functions before moving to the next development stage.

### Step 20. Understand the project directory

The final project should look like this:

```text
C:\MyWhatsApp
│
├── server
│   ├── node_modules
│   ├── package.json
│   ├── package-lock.json
│   └── server.js
│
└── client
    ├── node_modules
    ├── public
    ├── src
    │   ├── App.jsx
    │   ├── App.css
    │   ├── index.css
    │   └── main.jsx
    │
    ├── index.html
    ├── vite.config.js
    ├── package.json
    └── package-lock.json
```

The `node_modules` folders contain installed packages. They are created automatically by npm.

### Part 7 — Troubleshooting

The following are common errors that students may encounter.

| Problem                          | Possible solution                                          |
| -------------------------------- | ---------------------------------------------------------- |
| node is not recognized           | Reinstall Node.js or correct PATH and reopen PowerShell.   |
| npm is not recognized            | Check Node.js/npm installation.                            |
| Port 3000 already in use         | Stop the other server or choose another port.              |
| Port 5173 already in use         | Stop the other Vite process or use its new displayed port. |
| Browser shows connection refused | Make sure both terminals are running.                      |
| Messages aren't appearing        | Check the Vite proxy and Socket.IO server logs.            |
| Cannot find module               | Run npm install in the correct folder.                     |
| Blank React screen               | Check the browser developer console for errors.            |

### How to check browser errors

* Open Chrome.

* Press `F12`.

* Select Console.

* Look for red error messages.

* Read the error and identify the relevant file.

The Network tab can also help inspect WebSocket and Socket.IO connections.

### Important troubleshooting test

If messages aren't appearing, verify these three things:

* Backend is running on port 3000.

* Frontend is running on port 5173.

* `vite.config.js` contains the correct Socket.IO proxy configuration.

### Part 8 — Practical exercises for the student

After successfully completing the basic application, the student should perform the following exercises.

| Exercise | Task                                        |
| -------- | ------------------------------------------- |
| 1        | Change the application title.               |
| 2        | Change the background colour.               |
| 3        | Change the username.                        |
| 4        | Add a message counter.                      |
| 5        | Display the date and time of each message.  |
| 6        | Open three browsers and test communication. |
| 7        | Display a message when a user connects.     |
| 8        | Display a message when a user disconnects.  |

These exercises help the student understand how the frontend and backend interact.

### Part 9 — Further development: Convert the prototype into a proper messaging application

The initial version is intentionally simple. It demonstrates real-time communication, but it is not yet a complete WhatsApp-like application.

The next development stages should be:

Stage 1: Database integration

Use SQLite to save messages permanently so that messages remain available after restarting the server.

Stage 2: User registration and login

Create individual accounts with secure password hashing and authentication.

Stage 3: Private messaging

Use Socket.IO rooms so that only the intended recipients receive private messages.

Stage 4: Online status and typing indicators

Display whether users are online and when someone is typing.

Stage 5: Internet accessibility

Configure Cloudflare Tunnel to let people outside the local network access the application.

Stage 6: Security

Implement HTTPS, authentication, authorization, rate limiting, input validation and end-to-end encryption if required.

Security warning: Do not publish this initial prototype to the internet. It broadcasts messages to every connected browser, has no authentication and uses permissive CORS. The public version must first implement private messaging, secure authentication, appropriate origin restrictions and other security protections.

### Part 10 — Project completion and evaluation

### Expected learning outcomes

At the end of the project, the student should be able to explain:

* What is a frontend application?

* What is a backend server?

* What is Node.js?

* What is React?

* What is Socket.IO?

* What is the difference between HTTP and WebSocket communication?

* How do two browsers communicate through a server?

* What is localhost?

* What are ports 3000 and 5173?

* How can a locally hosted application be made accessible over the internet?

### Suggested viva questions

These questions can be used by the college project guide or faculty member.

| Question                                        | Expected answer                                                                   |
| ----------------------------------------------- | --------------------------------------------------------------------------------- |
| What is React?                                  | A JavaScript library for building user interfaces.                                |
| What is Node.js?                                | A JavaScript runtime used for backend development.                                |
| What is Express?                                | A framework for creating web servers and APIs.                                    |
| What is Socket.IO?                              | A library for real-time, bidirectional communication.                             |
| What is localhost?                              | The local computer address, usually 127.0.0.1.                                    |
| What is port 3000?                              | The port used by our backend server.                                              |
| What is port 5173?                              | The default Vite development server port.                                         |
| What is broadcasting?                           | Sending an event to all connected clients.                                        |
| Why do we need a database?                      | To store and retrieve messages and user information.                              |
| Can the application work without cloud hosting? | Yes, by running the server on a laptop and making it reachable over the internet. |

### Suggested project evaluation

| Assessment area           | Marks |
| ------------------------- | ----- |
| Software installation     | 10    |
| Project setup             | 10    |
| Backend development       | 20    |
| Frontend development      | 20    |
| Real-time communication   | 20    |
| Testing and demonstration | 10    |
| Understanding and viva    | 10    |
| Total                     | 100   |

### Part 11 — Final submission requirements

The student should submit the following:

* Complete source code of the project.

* Screenshots of the application in Chrome and Edge.

* Screenshot of the backend running in PowerShell.

* Screenshot showing messages exchanged between two browsers.

* A short project report explaining the architecture and technologies.

* A demonstration of the application to the faculty.

### Suggested project report structure

* Introduction

* Problem statement

* Project objectives

* Software and hardware requirements

* Technology stack

* System architecture

* Implementation

* Screenshots and testing

* Limitations

* Future enhancements

* Conclusion

### Suggested duration

### 5–7 days

Suggested schedule for a beginner

| Day | Activity                                             |
| --- | ---------------------------------------------------- |
| 1   | Install software and understand project architecture |
| 2   | Develop Node.js backend                              |
| 3   | Develop React frontend                               |
| 4   | Integrate Socket.IO                                  |
| 5   | Test using multiple browsers                         |
| 6   | Perform additional exercises                         |
| 7   | Prepare documentation and demonstration              |

My recommendation to the college student: Do not just copy and paste the code. Understand what each file does, modify the application, experiment with the code and explain how a message travels from one browser to another.

That is what makes this a useful software engineering learning project rather than simply a coding exercise.

The first milestone is simple: Get the application running in Chrome and Edge on the same Windows 11 laptop and successfully exchange messages. Once that works, move on to database integration and individual user accounts.
