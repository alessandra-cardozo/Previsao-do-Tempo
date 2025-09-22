<div align="center">

# 🌞 Previsão do Tempo

</div>

## 🔍 Sobre o Projeto

Este é um sistema de previsão do tempo responsivo, desenvolvido para fornecer informações atualizadas sobre as condições climáticas de qualquer localidade.

Com uma interface simples e intuitiva, o usuário pode:

- Consultar a temperatura atual
- Verificar se o tempo está ensolarado, nublado ou chuvoso
- Acompanhar a umidade do ar

A aplicação foi construída com:

- **Front-end:** HTML, CSS e JavaScript
- **Back-end:** Node.js com integração à API OpenWeatherMap

📡 Acesse o projeto online:  
👉 [https://previsao-do-tempo-iamd.onrender.com](https://previsao-do-tempo-iamd.onrender.com)

---

## ✨ Funcionalidades

- 📍 **Busca por cidade:** Digite o nome de uma cidade e obtenha a previsão em tempo real  
- 🌡️ **Temperatura atual:** Exibição clara em graus Celsius  
- 🌤️ **Condições climáticas:** Ensolarado, nublado, chuvoso, entre outros  
- 💧 **Umidade do ar:** Percentual atualizado da umidade  
- 📱 **Design responsivo:** Compatível com celulares, tablets e desktops  
- 🌐 **Integração com OpenWeatherMap:** Dados dinâmicos e confiáveis  
- 🔗 **Deploy online:** Hospedado na plataforma Render

---

## 💻 Tecnologias Utilizadas

| Tecnologia        | Descrição                                                                 |
|-------------------|---------------------------------------------------------------------------|
| **HTML**          | Estrutura da interface                                                    |
| **CSS**           | Estilização e responsividade                                              |
| **JavaScript**    | Interatividade no front-end                                               |
| **Node.js**       | Execução do servidor                                                      |
| **Express.js**    | Framework para rotas e gerenciamento do servidor                          |
| **dotenv**        | Gerenciamento seguro de variáveis de ambiente                             |
| **OpenWeatherMap**| API externa para dados meteorológicos                                     |
| **Render**        | Plataforma de deploy para deixar o projeto online                         |

---

## 🚀 Como Inicializar o Projeto

### 1. Instale o Node.js

- Acesse [https://nodejs.org](https://nodejs.org)
- Baixe a versão **LTS**
- Marque a opção **“Add to PATH”** durante a instalação
- Reinicie o computador após concluir

---

### 2. Crie a pasta do projeto

```bash
mkdir Previsao-do-Tempo
cd Previsao-do-Tempo
```

---

### 3. Inicialize o projeto com npm

```bash
npm init -y
```

---

### 4. Instale os pacotes necessários

```bash
npm install axios dotenv express
```

---

### 5. Crie o arquivo `.env`

Na raiz do projeto, crie o arquivo `.env` com sua chave da API:

```env
API_KEY=SUA_CHAVE_AQUI
```

---

### 6. Crie o arquivo `App.js`

```javascript
require('dotenv').config();
const express = require('express');
const axios = require('axios');

const app = express();
const PORT = 3000;

app.get('/', async (req, res) => {
  const cidade = 'São Paulo';
  const API_KEY = process.env.API_KEY;
  const url = `https://api.openweathermap.org/data/2.5/weather?q=${cidade}&appid=${API_KEY}&units=metric&lang=pt_br`;

  try {
    const response = await axios.get(url);
    const dados = response.data;
    res.send(`
      <h1>🌤️ Previsão do tempo para ${dados.name}</h1>
      <p>Temperatura: ${dados.main.temp}°C</p>
      <p>Sensação térmica: ${dados.main.feels_like}°C</p>
      <p>Condição: ${dados.weather[0].description}</p>
    `);
  } catch (error) {
    res.send('Erro ao buscar previsão: ' + error.message);
  }
});

app.listen(PORT, () => {
  console.log(`Servidor rodando na porta ${PORT}`);
});
```

---

### 7. Execute o servidor

```bash
node App.js
```

---

### 8. Acesse no navegador

```
http://localhost:3000
```

Você verá a previsão do tempo para São Paulo!

---


