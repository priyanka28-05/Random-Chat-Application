# ✨ Java Random Chat Application: Instant Fun, Real-time Connections! ✨

A simple, snappy, real-time chat application built with a powerhouse combo: **React.js (Next.js)** on the front, and **Spring Boot** providing the brainy backend. Get ready to connect instantly!



## 🌟 **Key Features – What Makes It Awesome?**

* 💬 **Real-Time Magic:** Thanks to **WebSockets**, watch your messages fly in instantly. No refresh needed!
* 🚪 **Come and Go:** Get immediate notifications when a new friend **joins** or someone **leaves** the chat.
* 👥 **Who's Online?** Always know who's in the room with the handy **online users list**.
* 📱 **Screen-Agnostic:** Whether you're on a massive desktop or your tiny phone, the **responsive design** has you covered.
* 👤 **Quick & Easy Access:** Just pick a **username** and you're in—simple authentication for a fast start!

---

## 🏗️ **Project Blueprint – Peek Behind the Curtains**

This project is neatly organized into two main parts, the backend brains and the frontend beauty.
## Project Structure



\`\`\`

java-random-chat/

├── backend/                 # Spring Boot backend

│   └── src/

│       └── main/

│           ├── java/

│           │   └── com/example/randomchat/

│           │       ├── config/

│           │       ├── controller/

│           │       ├── handler/

│           │       ├── model/

│           │       └── RandomChatApplication.java

│           └── resources/

│               └── application.properties

├── front/                   # Next.js frontend

│   ├── app/

│   ├── components/

│   ├── hooks/

│   ├── lib/

│   ├── types/

│   └── public/

└── README.md

---

## 🛠️ **Setup & Launch Guide – Let's Get This Party Started!**

Follow these simple steps to bring the chat application to life on your machine.

### 1. 🧠 Backend Setup (The Spring Boot Server)

First, we fire up the server that handles all the real-time connections!

1.  **Hop into the directory:**
    ```bash
    cd backend
    ```
2.  **Build the project (the clean way):**
    ```bash
    mvn clean install
    ```
3.  **IGNITION! Run the server:**
    ```bash
    mvn spring-boot:run
    ```
4.  🎉 **Success!** Your backend is now running at: `http://localhost:8080`

### 2. 💅 Frontend Setup (The Next.js Client)

Next, we launch the beautiful chat interface that connects to our server!

1.  **Jump into the frontend:**
    ```bash
    cd front
    ```
2.  **Install all the necessary gadgets:**
    ```bash
    npm install
    ```
3.  **Launch the development server:**
    ```bash
    npm run dev
    ```
4.  🚀 **Go Chat!** Open your browser to: `http://localhost:3000`

---

## 🤯 **How It Works – The Real-Time Secret**

It's all about **WebSockets**! Think of a WebSocket connection as an open telephone line between your browser (frontend) and the server (backend) that stays open forever.

1.  The **Spring Boot backend** sets up a fancy **WebSocket server** to be the central hub.
2.  When you open the app, the **React frontend** dials into this server.
3.  You type your username and **connect**. The backend immediately broadcasts a "User Joined!" message to everyone.
4.  You send a message. The frontend sends it down the open line to the backend.
5.  The backend instantly **broadcasts** that message to *all* other connected users.
6.  Messages arrive in real-time, instantly updating the chat log!

---

## 🔧 **The Stack – Our Power Tools**

A peek at the awesome technologies making this happen:

| Category | Tool | Version/Role |
| :--- | :--- | :--- |
| **Backend** | ☕ Java | 17 (Modern Java) |
| | 🚀 Spring Boot | 3.2.0 (The server framework) |
| | 🌐 Spring WebSocket | Handling all the real-time magic |
| | 💖 Lombok | Reducing boilerplate code |
| **Frontend** | ⚛️ React 18 | The component-based UI library |
| | ⏭️ Next.js 14 | The modern React framework (Routing, SSR) |
| | 🎨 Tailwind CSS | Utility-first styling for fast UI |
| | 💡 shadcn/ui | Beautiful, accessible UI components |
| | 🔌 WebSocket API | The browser's native real-time connection |

---

## 🔮 **Future Fun – What's Next?**

Got a feature idea? Let's make this chat even better!

* 🔒 **JWT Authentication:** Stop relying on just a username, let's secure this with proper login!
* 🤫 **Private Messaging:** Shhh... send a message only to one person.
* 🏘️ **Multiple Chat Rooms:** Separate spaces for different topics.
* 💾 **Message Persistence:** Save messages to a database so they don't disappear on refresh.
* ✍️ **Typing Indicators:** See when someone is drafting a reply!
* 📎 **File Sharing:** Upload images or documents.
* ✨ **Emojis & Rich Text:** Make the chat more expressive!
