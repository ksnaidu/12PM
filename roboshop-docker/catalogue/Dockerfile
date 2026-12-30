FROM node:20-alpine3.21 
WORKDIR /opt/server
COPY package.json .
COPY *.js .
RUN npm install
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop
RUN chown -R roboshop:roboshop /opt/server
ENV MONGO="true" \
      MONGO_URL="mongodb://mongodb:27017/catalogue"
USER roboshop
CMD ["node", "server.js"]
