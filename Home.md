# Welcome to the AminoappsREAPI wiki!
![alt tag](https://media-exp1.licdn.com/dms/image/C4D1BAQEwoHfh2Uwlkg/company-background_10000/0?e=2159024400&v=beta&t=rTGD7YioV171nHX4jESQRUe2IXTNlD4pQJwpITeshQk)
Unofficial client for working with rest-api [Aminoapps](https://aminoapps.com/).
# Quick start
* ## Instalation
> `$ npm i aminoapps-reapi`
* ## Client init
```typescript
import * as api from 'aminoapps-reapi' 
let client: api.AminoClient = new api.AminoClient(
    'address@gmail.com',
    'password',
    'device_id')    
```
* ## Answer on message
```ts
client.onMessage((message)=>{
   message.reply('reply text message')
})
```
 
 

This repository was based on https://github.com/beryll1um/amino.ts

