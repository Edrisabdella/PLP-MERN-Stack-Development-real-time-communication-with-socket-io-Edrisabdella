# PLP-MERN-Stack-Development-real-time-communication-with-socket-io-Edrisabdella
MERN-Stack-Development/real-time-communication-with-socket-io

<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Real-Time Chat Application</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        :root {
            --primary: #4361ee;
            --primary-dark: #3a56d4;
            --secondary: #7209b7;
            --success: #4cc9f0;
            --danger: #f72585;
            --warning: #f8961e;
            --light: #f8f9fa;
            --dark: #212529;
            --gray: #6c757d;
            --gray-light: #e9ecef;
            --border-radius: 8px;
            --shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            --transition: all 0.3s ease;
        }

        body {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .container {
            width: 100%;
            max-width: 1200px;
            background: white;
            border-radius: var(--border-radius);
            box-shadow: var(--shadow);
            overflow: hidden;
            display: flex;
            flex-direction: column;
            height: 90vh;
        }

        header {
            background: var(--primary);
            color: white;
            padding: 15px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 1.5rem;
            font-weight: bold;
        }

        .status {
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 0.9rem;
        }

        .status-dot {
            width: 10px;
            height: 10px;
            border-radius: 50%;
            background: var(--success);
        }

        .status.offline .status-dot {
            background: var(--danger);
        }

        main {
            display: flex;
            flex: 1;
            overflow: hidden;
        }

        .sidebar {
            width: 300px;
            background: var(--light);
            border-right: 1px solid var(--gray-light);
            display: flex;
            flex-direction: column;
            overflow: hidden;
        }

        .user-info {
            padding: 20px;
            border-bottom: 1px solid var(--gray-light);
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .avatar {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background: var(--primary);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
        }

        .user-details h3 {
            font-size: 1rem;
            margin-bottom: 4px;
        }

        .user-details p {
            font-size: 0.8rem;
            color: var(--gray);
        }

        .rooms, .users {
            padding: 15px 20px;
        }

        .section-title {
            font-size: 0.9rem;
            text-transform: uppercase;
            color: var(--gray);
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .room-list, .user-list {
            list-style: none;
        }

        .room-item, .user-item {
            padding: 10px 15px;
            border-radius: var(--border-radius);
            margin-bottom: 5px;
            cursor: pointer;
            transition: var(--transition);
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .room-item:hover, .user-item:hover {
            background: var(--gray-light);
        }

        .room-item.active {
            background: var(--primary);
            color: white;
        }

        .user-item {
            position: relative;
        }

        .user-status {
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background: var(--success);
            position: absolute;
            left: 0;
        }

        .chat-area {
            flex: 1;
            display: flex;
            flex-direction: column;
            overflow: hidden;
        }

        .chat-header {
            padding: 15px 20px;
            border-bottom: 1px solid var(--gray-light);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .chat-title {
            font-size: 1.2rem;
            font-weight: bold;
        }

        .chat-actions {
            display: flex;
            gap: 10px;
        }

        .btn {
            padding: 8px 15px;
            border: none;
            border-radius: var(--border-radius);
            cursor: pointer;
            transition: var(--transition);
            font-weight: 500;
            display: flex;
            align-items: center;
            gap: 5px;
        }

        .btn-primary {
            background: var(--primary);
            color: white;
        }

        .btn-primary:hover {
            background: var(--primary-dark);
        }

        .btn-outline {
            background: transparent;
            border: 1px solid var(--primary);
            color: var(--primary);
        }

        .btn-outline:hover {
            background: var(--primary);
            color: white;
        }

        .messages-container {
            flex: 1;
            padding: 20px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 15px;
            background: #f9f9f9;
        }

        .message {
            display: flex;
            gap: 10px;
            max-width: 70%;
        }

        .message.own {
            align-self: flex-end;
            flex-direction: row-reverse;
        }

        .message-avatar {
            width: 36px;
            height: 36px;
            border-radius: 50%;
            background: var(--primary);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
            font-size: 0.8rem;
            flex-shrink: 0;
        }

        .message-content {
            background: white;
            padding: 12px 15px;
            border-radius: 18px;
            box-shadow: var(--shadow);
            position: relative;
        }

        .message.own .message-content {
            background: var(--primary);
            color: white;
        }

        .message-header {
            display: flex;
            align-items: center;
            gap: 8px;
            margin-bottom: 5px;
        }

        .message-sender {
            font-weight: bold;
            font-size: 0.9rem;
        }

        .message-time {
            font-size: 0.7rem;
            opacity: 0.7;
        }

        .message-text {
            word-wrap: break-word;
        }

        .message-reactions {
            display: flex;
            gap: 5px;
            margin-top: 8px;
        }

        .reaction {
            background: rgba(255, 255, 255, 0.8);
            border: 1px solid var(--gray-light);
            padding: 2px 6px;
            border-radius: 12px;
            font-size: 0.7rem;
            cursor: pointer;
        }

        .message.own .reaction {
            background: rgba(255, 255, 255, 0.2);
            border-color: rgba(255, 255, 255, 0.3);
        }

        .typing-indicator {
            padding: 10px 20px;
            font-style: italic;
            color: var(--gray);
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .typing-dots {
            display: flex;
            gap: 3px;
        }

        .typing-dot {
            width: 6px;
            height: 6px;
            border-radius: 50%;
            background: var(--gray);
            animation: typing 1.4s infinite ease-in-out;
        }

        .typing-dot:nth-child(2) {
            animation-delay: 0.2s;
        }

        .typing-dot:nth-child(3) {
            animation-delay: 0.4s;
        }

        @keyframes typing {
            0%, 60%, 100% {
                transform: translateY(0);
            }
            30% {
                transform: translateY(-5px);
            }
        }

        .message-input-container {
            padding: 20px;
            border-top: 1px solid var(--gray-light);
            background: white;
        }

        .message-form {
            display: flex;
            gap: 10px;
        }

        .message-input {
            flex: 1;
            padding: 12px 15px;
            border: 1px solid var(--gray-light);
            border-radius: 24px;
            font-size: 1rem;
            resize: none;
            outline: none;
            transition: var(--transition);
        }

        .message-input:focus {
            border-color: var(--primary);
            box-shadow: 0 0 0 2px rgba(67, 97, 238, 0.2);
        }

        .send-btn {
            background: var(--primary);
            color: white;
            border: none;
            border-radius: 50%;
            width: 44px;
            height: 44px;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: var(--transition);
        }

        .send-btn:hover {
            background: var(--primary-dark);
        }

        .send-btn:disabled {
            background: var(--gray);
            cursor: not-allowed;
        }

        .login-container {
            display: flex;
            align-items: center;
            justify-content: center;
            height: 100vh;
            padding: 20px;
        }

        .login-card {
            background: white;
            padding: 40px;
            border-radius: var(--border-radius);
            box-shadow: var(--shadow);
            width: 100%;
            max-width: 400px;
        }

        .login-header {
            text-align: center;
            margin-bottom: 30px;
        }

        .login-header h1 {
            color: var(--primary);
            margin-bottom: 10px;
        }

        .login-header p {
            color: var(--gray);
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
        }

        .form-control {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid var(--gray-light);
            border-radius: var(--border-radius);
            font-size: 1rem;
            transition: var(--transition);
        }

        .form-control:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 2px rgba(67, 97, 238, 0.2);
        }

        .notification {
            position: fixed;
            top: 20px;
            right: 20px;
            padding: 15px 20px;
            background: white;
            border-radius: var(--border-radius);
            box-shadow: var(--shadow);
            border-left: 4px solid var(--primary);
            max-width: 300px;
            z-index: 1000;
            transform: translateX(150%);
            transition: transform 0.3s ease;
        }

        .notification.show {
            transform: translateX(0);
        }

        .notification.success {
            border-left-color: var(--success);
        }

        .notification.error {
            border-left-color: var(--danger);
        }

        .notification.warning {
            border-left-color: var(--warning);
        }

        .notification-content {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .notification-close {
            background: none;
            border: none;
            cursor: pointer;
            font-size: 1rem;
            color: var(--gray);
        }

        .reaction-options {
            display: flex;
            gap: 5px;
            margin-top: 5px;
        }

        .reaction-option {
            background: none;
            border: none;
            cursor: pointer;
            font-size: 1rem;
            padding: 2px 5px;
            border-radius: 4px;
            transition: var(--transition);
        }

        .reaction-option:hover {
            background: var(--gray-light);
        }

        .hidden {
            display: none;
        }

        @media (max-width: 768px) {
            .container {
                height: 100vh;
                border-radius: 0;
            }
            
            .sidebar {
                width: 250px;
            }
            
            .message {
                max-width: 85%;
            }
        }

        @media (max-width: 576px) {
            main {
                flex-direction: column;
            }
            
            .sidebar {
                width: 100%;
                height: 40vh;
            }
            
            .message {
                max-width: 90%;
            }
            
            .login-card {
                padding: 30px 20px;
            }
        }
    </style>
</head>
<body>
    <!-- Login Screen -->
    <div id="loginScreen" class="login-container">
        <div class="login-card">
            <div class="login-header">
                <h1><i class="fas fa-comments"></i> Socket.io Chat</h1>
                <p>Join the conversation in real-time</p>
            </div>
            <form id="loginForm">
                <div class="form-group">
                    <label for="username">Username</label>
                    <input type="text" id="username" class="form-control" placeholder="Enter your username" required maxlength="20">
                </div>
                <div class="form-group">
                    <label for="room">Select Room</label>
                    <select id="room" class="form-control">
                        <option value="general">General Chat</option>
                        <option value="random">Random Talk</option>
                        <option value="coding">Coding Discussion</option>
                    </select>
                </div>
                <button type="submit" class="btn btn-primary" style="width: 100%;">
                    <i class="fas fa-sign-in-alt"></i> Join Chat
                </button>
            </form>
            <div style="margin-top: 20px; padding-top: 20px; border-top: 1px solid var(--gray-light);">
                <h3 style="font-size: 1rem; margin-bottom: 10px;">Features:</h3>
                <ul style="list-style: none; padding: 0;">
                    <li style="display: flex; align-items: center; gap: 8px; margin-bottom: 8px;">
                        <i class="fas fa-check" style="color: var(--success);"></i> Real-time messaging
                    </li>
                    <li style="display: flex; align-items: center; gap: 8px; margin-bottom: 8px;">
                        <i class="fas fa-check" style="color: var(--success);"></i> Multiple chat rooms
                    </li>
                    <li style="display: flex; align-items: center; gap: 8px; margin-bottom: 8px;">
                        <i class="fas fa-check" style="color: var(--success);"></i> Typing indicators
                    </li>
                    <li style="display: flex; align-items: center; gap: 8px; margin-bottom: 8px;">
                        <i class="fas fa-check" style="color: var(--success);"></i> Online user list
                    </li>
                    <li style="display: flex; align-items: center; gap: 8px;">
                        <i class="fas fa-check" style="color: var(--success);"></i> Message reactions
                    </li>
                </ul>
            </div>
        </div>
    </div>

    <!-- Chat Application -->
    <div id="chatApp" class="container hidden">
        <header>
            <div class="logo">
                <i class="fas fa-comments"></i>
                <span>Socket.io Chat</span>
            </div>
            <div id="connectionStatus" class="status">
                <div class="status-dot"></div>
                <span>Connected</span>
            </div>
        </header>

        <main>
            <!-- Sidebar -->
            <div class="sidebar">
                <div class="user-info">
                    <div id="userAvatar" class="avatar">U</div>
                    <div class="user-details">
                        <h3 id="userName">User</h3>
                        <p id="userRoom">General Chat</p>
                    </div>
                </div>

                <div class="rooms">
                    <div class="section-title">
                        <i class="fas fa-hashtag"></i>
                        <span>Rooms</span>
                    </div>
                    <ul class="room-list">
                        <li class="room-item active" data-room="general">
                            <i class="fas fa-comment"></i>
                            <span>General Chat</span>
                        </li>
                        <li class="room-item" data-room="random">
                            <i class="fas fa-random"></i>
                            <span>Random Talk</span>
                        </li>
                        <li class="room-item" data-room="coding">
                            <i class="fas fa-code"></i>
                            <span>Coding Discussion</span>
                        </li>
                    </ul>
                </div>

                <div class="users">
                    <div class="section-title">
                        <i class="fas fa-users"></i>
                        <span>Online Users</span>
                    </div>
                    <ul id="userList" class="user-list">
                        <!-- Users will be populated by JavaScript -->
                    </ul>
                </div>
            </div>

            <!-- Chat Area -->
            <div class="chat-area">
                <div class="chat-header">
                    <div class="chat-title" id="currentRoomTitle">
                        <i class="fas fa-hashtag"></i> General Chat
                    </div>
                    <div class="chat-actions">
                        <button id="logoutBtn" class="btn btn-outline">
                            <i class="fas fa-sign-out-alt"></i> Logout
                        </button>
                    </div>
                </div>

                <div id="messagesContainer" class="messages-container">
                    <!-- Messages will be populated by JavaScript -->
                    <div class="welcome-message">
                        <div class="message">
                            <div class="message-avatar">S</div>
                            <div class="message-content">
                                <div class="message-header">
                                    <span class="message-sender">System</span>
                                    <span class="message-time" id="currentTime"></span>
                                </div>
                                <div class="message-text">
                                    Welcome to the chat! Start a conversation by typing a message below.
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <div id="typingIndicator" class="typing-indicator hidden">
                    <div class="typing-dots">
                        <div class="typing-dot"></div>
                        <div class="typing-dot"></div>
                        <div class="typing-dot"></div>
                    </div>
                    <span id="typingUsers"></span>
                </div>

                <div class="message-input-container">
                    <form id="messageForm" class="message-form">
                        <input type="text" id="messageInput" class="message-input" placeholder="Type a message..." maxlength="500">
                        <button type="submit" class="send-btn">
                            <i class="fas fa-paper-plane"></i>
                        </button>
                    </form>
                </div>
            </div>
        </main>
    </div>

    <!-- Notification Container -->
    <div id="notificationContainer"></div>

    <!-- Socket.io Client Library -->
    <script src="https://cdn.socket.io/4.7.2/socket.io.min.js"></script>

    <script>
        // Application State
        const state = {
            socket: null,
            currentUser: null,
            currentRoom: 'general',
            users: [],
            messages: [],
            typingUsers: [],
            isConnected: false
        };

        // DOM Elements
        const loginScreen = document.getElementById('loginScreen');
        const chatApp = document.getElementById('chatApp');
        const loginForm = document.getElementById('loginForm');
        const messageForm = document.getElementById('messageForm');
        const messageInput = document.getElementById('messageInput');
        const messagesContainer = document.getElementById('messagesContainer');
        const userList = document.getElementById('userList');
        const typingIndicator = document.getElementById('typingIndicator');
        const typingUsers = document.getElementById('typingUsers');
        const connectionStatus = document.getElementById('connectionStatus');
        const logoutBtn = document.getElementById('logoutBtn');
        const roomItems = document.querySelectorAll('.room-item');
        const currentRoomTitle = document.getElementById('currentRoomTitle');
        const userAvatar = document.getElementById('userAvatar');
        const userName = document.getElementById('userName');
        const userRoom = document.getElementById('userRoom');
        const notificationContainer = document.getElementById('notificationContainer');

        // Initialize the application
        function init() {
            // Set current time in welcome message
            document.getElementById('currentTime').textContent = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
            
            // Event listeners
            loginForm.addEventListener('submit', handleLogin);
            messageForm.addEventListener('submit', handleSendMessage);
            messageInput.addEventListener('input', handleTyping);
            logoutBtn.addEventListener('click', handleLogout);
            
            // Room selection
            roomItems.forEach(item => {
                item.addEventListener('click', () => {
                    const room = item.getAttribute('data-room');
                    changeRoom(room);
                });
            });
            
            // Initialize socket connection
            initializeSocket();
        }

        // Initialize Socket.io connection
        function initializeSocket() {
            // For demo purposes, we'll use a mock socket since we don't have a real server
            // In a real application, you would connect to your Socket.io server
            state.socket = {
                emit: (event, data) => {
                    console.log(`Emitting ${event}:`, data);
                    // Simulate server responses for demo
                    if (event === 'user_join') {
                        setTimeout(() => {
                            handleUserJoined(data);
                            handleUserListUpdate([data, ...state.users]);
                        }, 500);
                    } else if (event === 'send_message') {
                        setTimeout(() => {
                            handleNewMessage({
                                id: Date.now(),
                                sender: state.currentUser.username,
                                senderId: 'user1',
                                text: data.text,
                                timestamp: new Date().toISOString(),
                                room: state.currentRoom
                            });
                        }, 300);
                    } else if (event === 'typing_start') {
                        setTimeout(() => {
                            handleUserTyping(state.currentUser.username);
                        }, 200);
                    } else if (event === 'typing_stop') {
                        setTimeout(() => {
                            handleUserStopTyping(state.currentUser.username);
                        }, 200);
                    } else if (event === 'change_room') {
                        setTimeout(() => {
                            handleRoomChanged(data);
                        }, 500);
                    }
                },
                on: (event, callback) => {
                    // Mock event listeners for demo
                    console.log(`Listening for ${event}`);
                },
                disconnect: () => {
                    console.log('Disconnected from server');
                    state.isConnected = false;
                    updateConnectionStatus();
                }
            };
            
            // Simulate connection
            setTimeout(() => {
                state.isConnected = true;
                updateConnectionStatus();
                showNotification('Connected to chat server', 'success');
            }, 1000);
        }

        // Handle user login
        function handleLogin(e) {
            e.preventDefault();
            
            const username = document.getElementById('username').value.trim();
            const room = document.getElementById('room').value;
            
            if (!username) {
                showNotification('Please enter a username', 'error');
                return;
            }
            
            state.currentUser = {
                username,
                room,
                id: 'user' + Date.now()
            };
            
            // Update UI
            userAvatar.textContent = username.charAt(0).toUpperCase();
            userName.textContent = username;
            userRoom.textContent = room.charAt(0).toUpperCase() + room.slice(1) + ' Room';
            
            // Show chat app
            loginScreen.classList.add('hidden');
            chatApp.classList.remove('hidden');
            
            // Join the room
            state.socket.emit('user_join', {
                username: state.currentUser.username,
                room: state.currentUser.room
            });
            
            showNotification(`Welcome to ${room} room, ${username}!`, 'success');
        }

        // Handle sending messages
        function handleSendMessage(e) {
            e.preventDefault();
            
            const messageText = messageInput.value.trim();
            
            if (!messageText || !state.currentUser) return;
            
            // Send message
            state.socket.emit('send_message', {
                text: messageText,
                room: state.currentRoom
            });
            
            // Clear input
            messageInput.value = '';
            
            // Stop typing indicator
            state.socket.emit('typing_stop');
        }

        // Handle typing indicator
        let typingTimeout;
        function handleTyping() {
            if (!state.currentUser) return;
            
            // Start typing
            state.socket.emit('typing_start');
            
            // Clear previous timeout
            clearTimeout(typingTimeout);
            
            // Set timeout to stop typing after 1 second of inactivity
            typingTimeout = setTimeout(() => {
                state.socket.emit('typing_stop');
            }, 1000);
        }

        // Handle logout
        function handleLogout() {
            state.socket.disconnect();
            state.currentUser = null;
            state.users = [];
            state.messages = [];
            
            // Reset UI
            chatApp.classList.add('hidden');
            loginScreen.classList.remove('hidden');
            messagesContainer.innerHTML = `
                <div class="welcome-message">
                    <div class="message">
                        <div class="message-avatar">S</div>
                        <div class="message-content">
                            <div class="message-header">
                                <span class="message-sender">System</span>
                                <span class="message-time">${new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })}</span>
                            </div>
                            <div class="message-text">
                                Welcome to the chat! Start a conversation by typing a message below.
                            </div>
                        </div>
                    </div>
                </div>
            `;
            userList.innerHTML = '';
            
            showNotification('You have been logged out', 'warning');
        }

        // Change room
        function changeRoom(room) {
            if (room === state.currentRoom) return;
            
            // Update UI
            roomItems.forEach(item => {
                if (item.getAttribute('data-room') === room) {
                    item.classList.add('active');
                } else {
                    item.classList.remove('active');
                }
            });
            
            state.currentRoom = room;
            currentRoomTitle.innerHTML = `<i class="fas fa-hashtag"></i> ${room.charAt(0).toUpperCase() + room.slice(1)}`;
            
            // Emit room change
            state.socket.emit('change_room', room);
            
            // Clear messages for the new room (in a real app, you'd load room-specific messages)
            state.messages = state.messages.filter(msg => msg.room === room);
            renderMessages();
            
            showNotification(`Joined ${room} room`, 'success');
        }

        // Handle new message
        function handleNewMessage(message) {
            state.messages.push(message);
            renderMessages();
            
            // Scroll to bottom
            messagesContainer.scrollTop = messagesContainer.scrollHeight;
        }

        // Handle user joined
        function handleUserJoined(user) {
            showNotification(`${user.username} joined the chat`, 'success');
        }

        // Handle user list update
        function handleUserListUpdate(users) {
            state.users = users;
            renderUserList();
        }

        // Handle user typing
        function handleUserTyping(username) {
            if (!state.typingUsers.includes(username)) {
                state.typingUsers.push(username);
            }
            updateTypingIndicator();
        }

        // Handle user stop typing
        function handleUserStopTyping(username) {
            state.typingUsers = state.typingUsers.filter(user => user !== username);
            updateTypingIndicator();
        }

        // Handle room changed
        function handleRoomChanged(room) {
            state.currentRoom = room;
            showNotification(`You joined ${room} room`, 'success');
        }

        // Render messages
        function renderMessages() {
            // Filter messages for current room
            const roomMessages = state.messages.filter(msg => msg.room === state.currentRoom);
            
            // Clear messages container (except welcome message)
            const welcomeMessage = messagesContainer.querySelector('.welcome-message');
            messagesContainer.innerHTML = '';
            if (welcomeMessage && roomMessages.length === 0) {
                messagesContainer.appendChild(welcomeMessage);
            }
            
            // Add messages
            roomMessages.forEach(message => {
                const messageElement = createMessageElement(message);
                messagesContainer.appendChild(messageElement);
            });
        }

        // Create message element
        function createMessageElement(message) {
            const isOwnMessage = message.sender === state.currentUser.username;
            
            const messageDiv = document.createElement('div');
            messageDiv.className = `message ${isOwnMessage ? 'own' : ''}`;
            
            const avatar = document.createElement('div');
            avatar.className = 'message-avatar';
            avatar.textContent = message.sender.charAt(0).toUpperCase();
            
            const content = document.createElement('div');
            content.className = 'message-content';
            
            const header = document.createElement('div');
            header.className = 'message-header';
            
            const sender = document.createElement('span');
            sender.className = 'message-sender';
            sender.textContent = message.sender;
            
            const time = document.createElement('span');
            time.className = 'message-time';
            time.textContent = new Date(message.timestamp).toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
            
            header.appendChild(sender);
            header.appendChild(time);
            
            const text = document.createElement('div');
            text.className = 'message-text';
            text.textContent = message.text;
            
            content.appendChild(header);
            content.appendChild(text);
            
            // Add reaction options for demo
            if (!isOwnMessage) {
                const reactions = document.createElement('div');
                reactions.className = 'reaction-options';
                
                const reactionsList = ['👍', '❤️', '😂', '😮', '😢'];
                reactionsList.forEach(reaction => {
                    const btn = document.createElement('button');
                    btn.className = 'reaction-option';
                    btn.textContent = reaction;
                    btn.addEventListener('click', () => {
                        showNotification(`You reacted with ${reaction}`, 'success');
                    });
                    reactions.appendChild(btn);
                });
                
                content.appendChild(reactions);
            }
            
            messageDiv.appendChild(avatar);
            messageDiv.appendChild(content);
            
            return messageDiv;
        }

        // Render user list
        function renderUserList() {
            userList.innerHTML = '';
            
            state.users.forEach(user => {
                const userItem = document.createElement('li');
                userItem.className = 'user-item';
                
                const status = document.createElement('div');
                status.className = 'user-status';
                
                const avatar = document.createElement('div');
                avatar.className = 'message-avatar';
                avatar.textContent = user.username.charAt(0).toUpperCase();
                avatar.style.width = '24px';
                avatar.style.height = '24px';
                avatar.style.fontSize = '0.7rem';
                
                const name = document.createElement('span');
                name.textContent = user.username;
                
                userItem.appendChild(status);
                userItem.appendChild(avatar);
                userItem.appendChild(name);
                
                userList.appendChild(userItem);
            });
        }

        // Update typing indicator
        function updateTypingIndicator() {
            if (state.typingUsers.length > 0) {
                typingIndicator.classList.remove('hidden');
                if (state.typingUsers.length === 1) {
                    typingUsers.textContent = `${state.typingUsers[0]} is typing...`;
                } else if (state.typingUsers.length === 2) {
                    typingUsers.textContent = `${state.typingUsers[0]} and ${state.typingUsers[1]} are typing...`;
                } else {
                    typingUsers.textContent = `${state.typingUsers.length} people are typing...`;
                }
            } else {
                typingIndicator.classList.add('hidden');
            }
        }

        // Update connection status
        function updateConnectionStatus() {
            if (state.isConnected) {
                connectionStatus.classList.remove('offline');
                connectionStatus.querySelector('span').textContent = 'Connected';
            } else {
                connectionStatus.classList.add('offline');
                connectionStatus.querySelector('span').textContent = 'Disconnected';
            }
        }

        // Show notification
        function showNotification(message, type = 'info') {
            const notification = document.createElement('div');
            notification.className = `notification ${type}`;
            
            const content = document.createElement('div');
            content.className = 'notification-content';
            
            let icon = 'info-circle';
            if (type === 'success') icon = 'check-circle';
            if (type === 'error') icon = 'exclamation-circle';
            if (type === 'warning') icon = 'exclamation-triangle';
            
            content.innerHTML = `
                <i class="fas fa-${icon}"></i>
                <span>${message}</span>
                <button class="notification-close"><i class="fas fa-times"></i></button>
            `;
            
            notification.appendChild(content);
            notificationContainer.appendChild(notification);
            
            // Show notification
            setTimeout(() => {
                notification.classList.add('show');
            }, 100);
            
            // Close button
            const closeBtn = notification.querySelector('.notification-close');
            closeBtn.addEventListener('click', () => {
                notification.classList.remove('show');
                setTimeout(() => {
                    notification.remove();
                }, 300);
            });
            
            // Auto remove after 5 seconds
            setTimeout(() => {
                if (notification.parentNode) {
                    notification.classList.remove('show');
                    setTimeout(() => {
                        notification.remove();
                    }, 300);
                }
            }, 5000);
        }

        // Add some demo messages for illustration
        function addDemoMessages() {
            const demoMessages = [
                {
                    id: 1,
                    sender: 'Alice',
                    senderId: 'user1',
                    text: 'Hello everyone! 👋',
                    timestamp: new Date(Date.now() - 600000).toISOString(),
                    room: 'general'
                },
                {
                    id: 2,
                    sender: 'Bob',
                    senderId: 'user2',
                    text: 'Hey Alice! How are you doing today?',
                    timestamp: new Date(Date.now() - 550000).toISOString(),
                    room: 'general'
                },
                {
                    id: 3,
                    sender: 'Charlie',
                    senderId: 'user3',
                    text: 'I just finished working on a new project using Socket.io!',
                    timestamp: new Date(Date.now() - 500000).toISOString(),
                    room: 'general'
                },
                {
                    id: 4,
                    sender: 'Alice',
                    senderId: 'user1',
                    text: 'That sounds interesting! Tell us more about it.',
                    timestamp: new Date(Date.now() - 450000).toISOString(),
                    room: 'general'
                }
            ];
            
            state.messages = demoMessages;
        }

        // Initialize the app when the page loads
        window.addEventListener('DOMContentLoaded', () => {
            init();
            addDemoMessages();
        });
    </script>
</body>
</html>