# DemoNTrade

<img width="256" height="256" alt="image" src="https://github.com/user-attachments/assets/b676a815-0890-4b7b-8985-58707b667ee2" />

Umbrella repo for overall introduction

Specific Client-Server side repositories *(Can be inaccessible to prevent appearing on plagiarism checks)*: 

### DemoNTrade - [BackEnd Project](https://github.com/K4chur/DemoNTrade-BackEnd) - [FrontEnd Project](https://github.com/K4chur/DemoNTrade-FrontEnd)

### DemoNTrade – Frontend
---

## Features
- **Home page**:
<img width="492" height="235" alt="image" src="https://github.com/user-attachments/assets/7405761b-2037-4c53-8eeb-b902adf53254" />
<img width="492" height="235" alt="image" src="https://github.com/user-attachments/assets/e5d21ce9-226e-435f-9933-04d269f92a98" />

- **Login/Register** with email verification 
<img width="492" height="235" alt="image" src="https://github.com/user-attachments/assets/b433c7e9-a41d-49ec-8f5d-fadd1085f058" /> 
<img width="492" height="235" alt="image" src="https://github.com/user-attachments/assets/423b5e6a-af0d-43ca-881d-2bf3bdbbd342" />

- **Navbar + Profile selector** with balance auto-update
  - Profile creation module
<img width="1918" height="152" alt="image" src="https://github.com/user-attachments/assets/b7122d17-a7c0-45da-8232-361a30d4bfcf" />
<img width="517" height="456" alt="image" src="https://github.com/user-attachments/assets/037b4ab9-cd7e-4f94-8f70-e669553bbeb9" />

- **Trading page**:
  - TradingView chart
  - Place buy/sell trades
  - Close/delete trades, SL/TP implementation
  - Place/cancel limit orders
  - Pending orders, status, linked trades
<img width="1920" height="1330" alt="image" src="https://github.com/user-attachments/assets/905a6777-4359-4e5c-9f9d-6ddba5266fb9" /> 

- **Statistics page**:
  - Aggregate PnL by profile/symbol
  - Aggregated PnL by day
  - Interactive filters
 <img width="1919" height="424" alt="image" src="https://github.com/user-attachments/assets/91988f16-7554-46f8-8253-a1d7a3385ac1" />
    
- **Chat popup**:
  - Talk with an **LLM assistant**
  - Assistant analyzes **your trading data** and gives insights
<img width="514" height="573" alt="image" src="https://github.com/user-attachments/assets/5513c8dd-bb1d-4581-83da-57b94021780a" />

---

## Tech stack
- Angular 17 (standalone components)  
- RxJS (BehaviorSubjects, combineLatest)  
- Bootstrap 5 for styling  
- Custom toast + modal services  
- TradingView widget for charts  

---

## Run
```bash
npm install
ng serve
```
---
### DemoNTrade – BackEnd
---

## Features
- **JWT authentication** with email verification on register
- **Profiles** with individual balances and statistics
- **Trades**: open/close, auto-close with Stop-Loss and Take-Profit schedulers
- **Orders**: limit orders implementation with schedulers, linked to resulting trades
- **Price feed** via Binance WebSocket (with cache + mock generation in case of connection lost to keep the demo space active)
- **Balance auto-updates** from trades  
- **Statistics API** for profiles/symbols  
- **LLM Chat API** – analyze your trading data and provide insights/advice

---

## Endpoints
- `context path: /api`
- `POST /auth/login`, `POST /auth/register`, `POST /auth/refresh-token`
- `GET /profiles`, `GET /profiles/{id}/balance`,`POST /profiles/add`, `DELETE /profiles/{id}`
- `GET /trades`, `POST /trades`, `POST /trades/{id}/close`, `DELETE /trades/{id}/`, `DELETE /trades/bulk`
- `GET /orders`, `POST /orders`, `POST /orders/{id}`
- `GET /stats/symbols` ,`GET /stats/summary?profileId=1&symbol=BTCUSDT`
- `GET /users/me`
- `GET /prices?symbol=BTCUSDT`
- `POST /llm/chat`

---

## Tech stack
- Spring Boot 3  
- Spring Security + JWT  
- JPA/Hibernate + MySQL
- FlyWay migrations
- Binance WebSocket API  
- Scheduled tasks for order fills (SL/TP triggers)  
- Ollama LLM integration  

---

## Run
```bash
mvn spring-boot:run
```

---
LLM integration info
---

## Overview
DemoNTrade includes an **LLM-powered assistant** that analyzes your trading data and answers user questions in natural language.  
It helps users **reflect on mistakes, understand statistics, and get insights** into trading performance, without being punished for errors.

The LLM is not just a chatbot — it has **access to your profile, trades, balances, and statistics**, so its answers are contextual.

---

## Technology Used

- **Ollama** was used for local LLM hosting.  
  - Allows running open-source models (like `mistral`, `llama2`, `gemma`, etc.) directly on the backend server.  
  - Free, no external API costs.

- **Spring Boot Integration**  
  - Backend calls Ollama’s **HTTP API** from the `ChatController`.  
  - Streaming responses are supported: Ollama sends multiple `done: false` chunks until the final `done: true`.  
  - Messages are stored in the DB (`chat_sessions`, `chat_messages`).

---

## Configuration

### Backend
- Config property for Ollama API endpoint:
  ```yaml
  llm:
    url: http://localhost:11434/api/chat
  ```

- Models can be swapped (default: `mistral`):
  ```yaml
  llm:
    model: mistral
  ```

### Frontend
- Angular service (`ChatService`) wraps `/api/chat` calls.  
- Chat component displays messages and handles **streamed responses** from backend.  

---

## Parameters

- `role`: `"user"` or `"assistant"` (for chat history).  
- `content`: the text of the message.  
- `createdAt`: timestamp.  

### Example Request
```json
{
  "model": "mistral",
  "messages": [
    {"role":"system","content":"You are a trading assistant analyzing user data."},
    {"role":"user","content":"How did I perform this week?"}
  ],
  "stream": true
}
```

The backend streams responses back to frontend until the final chunk is received.

---

## Example Usage

**User:** “How did my ETH trades perform last week?”  
**Assistant:** “You placed 4 ETH trades. 3 were profitable (+$210), 1 loss (-$50). Net gain: +$160. Your risk-reward ratio was healthy.”

---

## Future Extensions

- Summarize **daily/weekly trading reports** via email.  
- Compare performance across **profiles or symbols**.  
- Provide **learning recommendations** based on mistakes.  
- Experiment with different open-source models (`LLaMA 3`, `Mixtral`, `DeepSeek`).  

---
