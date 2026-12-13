FROM nginx:18-alpine

WORKDIR /app

COPY packages*.json ./

RUN npm install --omit=dev

COPY . .

EXPOSE 3000
