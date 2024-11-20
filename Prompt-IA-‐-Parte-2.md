### PROMPT: 
adecuar el desarrollo para utilizar un chatbot virtual que deberá atender en un puerto especifico del servidor de backend
### RESPUESTA: 
Para integrar un chatbot virtual que funcione en un puerto específico del servidor backend, podemos crear un microservicio dedicado al chatbot dentro de nuestro proyecto de backend, que escuche en un puerto diferente al puerto principal de la API.

A continuación, te presento una estructura para lograr esto:

1. **Microservicio de Chatbot** en el backend utilizando un servidor WebSocket en un puerto específico para manejar la comunicación en tiempo real.
2. **Integración con la landing page** en Next.js para que el asistente virtual (botón en la parte inferior derecha) se conecte al chatbot mediante WebSocket.

### Paso 1: Configura el Microservicio de Chatbot en el Backend

1. Vamos a modificar el backend para que incluya un servidor WebSocket que funcione en un puerto específico, diferente del puerto principal de la API.
2. Usaremos el paquete `ws` para implementar el servidor WebSocket.

#### A) Instala el Paquete WebSocket

En el backend (`zapateria-backend`), instala el paquete `ws`:

```bash
npm install ws
```

#### B) Configura el Servidor WebSocket en un Puerto Específico

Crea un archivo `chatbot.js` dentro de la carpeta de backend para configurar el servidor del chatbot:

```javascript
// chatbot.js
const WebSocket = require('ws');

// Elige un puerto específico para el chatbot
const CHATBOT_PORT = 3002;

// Crea el servidor WebSocket
const wss = new WebSocket.Server({ port: CHATBOT_PORT }, () => {
    console.log(`Chatbot service running on ws://localhost:${CHATBOT_PORT}`);
});

wss.on('connection', (ws) => {
    console.log('Nuevo cliente conectado al chatbot');

    // Respuesta de bienvenida al cliente
    ws.send('¡Hola! Soy tu asistente virtual. ¿En qué puedo ayudarte?');

    // Escucha los mensajes entrantes desde el cliente
    ws.on('message', (message) => {
        console.log(`Mensaje recibido del cliente: ${message}`);

        // Lógica de respuesta del chatbot
        let response;
        if (message.toLowerCase().includes('precio')) {
            response = 'Puedes encontrar todos nuestros precios en la sección de productos.';
        } else if (message.toLowerCase().includes('ayuda')) {
            response = 'Claro, ¿en qué área necesitas ayuda?';
        } else {
            response = 'Lo siento, no entendí tu consulta. ¿Podrías reformularla?';
        }

        // Envía la respuesta al cliente
        ws.send(response);
    });

    // Maneja la desconexión del cliente
    ws.on('close', () => {
        console.log('Cliente desconectado del chatbot');
    });
});

module.exports = wss;
```

#### C) Configura `server.js` para Ejecutar el Microservicio de Chatbot

En `server.js`, importa y ejecuta el servidor del chatbot para que comience a funcionar en paralelo con el servidor de la API:

```javascript
// server.js
const express = require('express');
const cors = require('cors');
const { sql, connectToDb } = require('./db');
const app = express();

// Inicia el chatbot en el puerto 3002
require('./chatbot');

app.use(cors());
app.use(express.json());

connectToDb();

app.get('/api/products', async (req, res) => {
    try {
        const result = await sql.query`SELECT * FROM productos`;
        res.json(result.recordset);
    } catch (error) {
        console.error('Error fetching products:', error);
        res.status(500).send('Error fetching products');
    }
});

app.listen(3001, () => console.log('Server running on http://localhost:3001'));
```

### Paso 2: Conecta el Frontend con el Chatbot a través de WebSocket

Ahora que tenemos el microservicio del chatbot ejecutándose en el puerto `3002`, actualizaremos el frontend en Next.js para que el botón del asistente virtual se conecte a este chatbot.

#### A) Modifica el Componente de Asistente Virtual en `pages/index.js`

En el archivo de la página principal, añade la lógica de WebSocket para conectarse al chatbot:

```javascript
// pages/index.js
import { useState, useEffect } from 'react';

export default function Home() {
    const [chatOpen, setChatOpen] = useState(false);
    const [chatMessages, setChatMessages] = useState([]);
    const [message, setMessage] = useState('');
    const [ws, setWs] = useState(null);

    useEffect(() => {
        // Conecta al servidor WebSocket del chatbot en el puerto 3002
        const socket = new WebSocket('ws://localhost:3002');
        setWs(socket);

        // Configura el manejo de mensajes entrantes
        socket.onmessage = (event) => {
            setChatMessages((prevMessages) => [...prevMessages, { sender: 'bot', text: event.data }]);
        };

        return () => {
            socket.close();
        };
    }, []);

    const sendMessage = () => {
        if (message.trim() !== '' && ws) {
            ws.send(message);
            setChatMessages((prevMessages) => [...prevMessages, { sender: 'user', text: message }]);
            setMessage('');
        }
    };

    return (
        <div className="container">
            <header className="my-4 text-center">
                <h1>Calidad en cada paso</h1>
            </header>

            <div className="virtual-assistant">
                <button className="btn btn-secondary" onClick={() => setChatOpen(!chatOpen)}>
                    {chatOpen ? 'Cerrar Asistente' : '¿Necesitas ayuda?'}
                </button>
                {chatOpen && (
                    <div className="chat-window">
                        <div className="chat-messages">
                            {chatMessages.map((msg, index) => (
                                <p key={index} className={msg.sender === 'bot' ? 'bot-message' : 'user-message'}>
                                    {msg.text}
                                </p>
                            ))}
                        </div>
                        <input
                            type="text"
                            value={message}
                            onChange={(e) => setMessage(e.target.value)}
                            placeholder="Escribe tu mensaje..."
                        />
                        <button className="btn btn-primary" onClick={sendMessage}>Enviar</button>
                    </div>
                )}
            </div>
        </div>
    );
}
```

#### B) Estilos para el Chatbot en `globals.css`

Añade algunos estilos en `styles/globals.css` para mejorar la apariencia de la ventana de chat:

```css
.virtual-assistant {
    position: fixed;
    bottom: 20px;
    right: 20px;
    z-index: 1000;
}

.virtual-assistant .chat-window {
    background-color: white;
    border: 1px solid #ddd;
    box-shadow: 0px 0px 10px rgba(0, 0, 0, 0.2);
    border-radius: 5px;
    padding: 10px;
    max-width: 300px;
    width: 100%;
}

.chat-messages {
    max-height: 200px;
    overflow-y: auto;
    margin-bottom: 10px;
}

.user-message {
    text-align: right;
    color: blue;
}

.bot-message {
    text-align: left;
    color: green;
}

.chat-window input[type="text"] {
    width: calc(100% - 80px);
    margin-right: 5px;
}
```

### Ejecución

1. Inicia el servidor de la API en el backend:
   ```bash
   node server.js
   ```

2. Inicia el frontend en Next.js:
   ```bash
   npm run dev
   ```

Ahora, el chatbot debe aparecer en la esquina inferior derecha, permitiendo a los usuarios interactuar con el asistente en tiempo real a través de WebSocket en el puerto `3002`. El asistente enviará y recibirá mensajes, respondiendo a las consultas según las reglas configuradas.
