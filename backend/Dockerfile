# -----------------------------
# Etapa 1: Imagem base Node
# -----------------------------
FROM node:18-alpine

# -----------------------------
# Etapa 2: Diretório de trabalho
# -----------------------------
WORKDIR /app

# -----------------------------
# Etapa 3: Copiar arquivos de dependências
# -----------------------------
COPY package*.json ./

# -----------------------------
# Etapa 4: Instalar dependências
# -----------------------------
RUN npm install

# -----------------------------
# Etapa 5: Copiar todo o código
# -----------------------------
COPY . .

# -----------------------------
# Etapa 6: Expor porta padrão do servidor
# -----------------------------
EXPOSE 3001

# -----------------------------
# Etapa 7: Comando para iniciar o servidor
# -----------------------------
CMD ["npm", "run", "dev"]
