FROM node:22.23.4

RUN npm install --location=global npm@12.2.3
RUN rm -rf /root/.npm/_cacache/tmp

WORKDIR /project

CMD npm start