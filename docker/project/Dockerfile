FROM node:22.24.0

RUN npm install --location=global npm@12.2.3
RUN rm -rf /root/.npm/_cacache/tmp

WORKDIR /project

CMD npm start