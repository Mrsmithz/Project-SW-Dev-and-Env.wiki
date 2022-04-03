## สรุปการสร้าง Dockerfile

###### Frontend


1. ระบุ Base Image ที่ใช้ใน Container

```

FROM node:16.14-alpine

```

2. กำหนด Working Directory

```

WORKDIR /usr/app

```

3. คัดลอกไฟล์ package.json ลงใน Working Directory

```

COPY package.json ./

```

4. คัดลอกไฟล์ yarn.lock ลงใน Working Directory

```

COPY yarn.lock ./

```

5. ใช้คำสั่ง yarn add sharp เพื่อเพิ่มประสิทธิภาพสำหรับ production

```

RUN yarn add sharp

```

6. ใช้คำสั่ง yarn install สำหรับติดตั้ง dependencies

```

RUN yarn install

```

7. คัดลอกไฟล์ทั้งหมดลงใน Working Directory

```

COPY ./ ./

```

8. ใช้คำสั่ง npm run build สำหรับ Build

```

RUN npm run build

```

9. ระบุ Port ภายใน Container

```

EXPOSE 3000

```

10. กำหนดคำสั่งสำหรับรัน

```

CMD ["npm", "start"]

```

###### Backend

1. ระบุ Base Image ที่ใช้ใน Container

```

FROM node:16.14-alpine

```

2. กำหนด Working Directory

```

WORKDIR /usr/app

```

3. คัดลอกไฟล์ package.json และ package-lock.json ลงใน Working Directory

```

COPY package*.json ./

```

4. ใช้คำสั่ง nom install สำหรับติดตั้ง dependencies

```

RUN npm install

```

5. คัดลอกไฟล์ทั้งหมดลงใน Working Directory

```

COPY ./ ./

```

6. ระบุ Port ภายใน Container

```

EXPOSE 8000

```

7. กำหนดคำสั่งสำหรับรัน

```

CMD ["npm", "run", "serve"]

```
