# 1️⃣ Imagem base com Node.js
FROM node:22-alpine

# 2️⃣ Diretório de trabalho dentro do container
WORKDIR /app

# 3️⃣ Copiar package.json e package-lock.json para instalar dependências
COPY package*.json ./

# 4️⃣ Instalar dependências
RUN npm install

# 5️⃣ Copiar todo o código do frontend para o container
COPY . .

# 6️⃣ Expor a porta que o Vite usa
EXPOSE 5173

# 7️⃣ Comando para rodar o frontend em modo de desenvolvimento
CMD ["npm", "run", "dev", "--", "--host"]
