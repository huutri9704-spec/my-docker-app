# Sử dụng image node chính thức
FROM node:18-alpine

WORKDIR /app

# Copy file package để install trước (tối ưu cache)
COPY package*.json ./
RUN npm install

# Copy toàn bộ code
COPY . .

# Chạy app
CMD ["npm", "start"]
EXPOSE 3000