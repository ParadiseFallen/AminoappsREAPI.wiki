# Welcome to the AminoappsREAPI wiki!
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

