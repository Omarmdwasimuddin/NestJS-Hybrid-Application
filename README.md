# NestJS Hybrid Application (REST API + TCP Microservice)

**Hybrid application** মানে একটিই NestJS app একসাথে দুইভাবে request নেয়: browser বা client থেকে **HTTP**, আর অন্য service থেকে **TCP** message।

---

## ১. পুরো ব্যাপারটা এক নজরে

```text
Browser / Frontend ──HTTP (:3000)──┐
                                   ├──> hybrid-app
অন্য Microservice  ──TCP  (:8889)──┘
```

| অংশ | কাজ |
|---|---|
| `NestFactory.create()` | HTTP app তৈরি করে |
| `connectMicroservice()` | সেই app-এর সাথে TCP listener যোগ করে |
| `startAllMicroservices()` | TCP listener চালু করে |
| `listen(3000)` | HTTP server চালু করে |
| `@Get()` | HTTP request ধরে |
| `@MessagePattern()` | TCP message ধরে |

---

## ২. Project তৈরি

```bash
nest new hybrid-app
cd hybrid-app
npm i @nestjs/microservices@^11
```

`nest` command না থাকলে আগে `npm i -g @nestjs/cli` চালাও।

---

## ৩. `src/main.ts`

```ts
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';
import { Transport, MicroserviceOptions } from '@nestjs/microservices';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.connectMicroservice<MicroserviceOptions>({
    transport: Transport.TCP,
    options: {
      port: 8889,
    },
  });

  await app.startAllMicroservices();
  await app.listen(3000);
  console.log('Hybrid App is running on port 3000 (REST) and 8889 (TCP)');
}
bootstrap();
```

---

## ৪. `src/app.controller.ts`

```ts
import { Controller, Get } from '@nestjs/common';
import { AppService } from './app.service';
import { MessagePattern } from '@nestjs/microservices';

@Controller()
export class AppController {
  constructor(private readonly appService: AppService) {}

  @Get('hello')
  getHello(): string {
    return 'Hello from REST API!';
  }

  @MessagePattern({ cmd: 'get_status' })
  getStatus(data: any): string {
    console.log('Microservice received', data);
    return 'Microservice is Active';
  }
}
```

একই controller-এ HTTP ও TCP দুই ধরনের handler রাখা যায়।

> Generator-এর বানানো `app.controller.spec.ts` পুরোনো `Hello World!` আশা করে, তাই test fail করবে। সেটি update করে নাও।

---

## ৫. Run করা

```bash
npm run start:dev
```

---

## ৬. Test

### REST API

```bash
curl http://localhost:3000/hello
```

```text
Hello from REST API!
```

### TCP Microservice

TCP port browser দিয়ে test করা যায় না। Project-এর root-এ `test-client.js` বানাও:

```js
import { ClientProxyFactory, Transport } from '@nestjs/microservices';
import { firstValueFrom } from 'rxjs';

async function main() {
  const client = ClientProxyFactory.create({
    transport: Transport.TCP,
    options: { port: 8889 },
  });

  try {
    const reply = await firstValueFrom(
      client.send({ cmd: 'get_status' }, { from: 'test-client' }),
    );
    console.log('Reply:', reply);
  } finally {
    client.close(); // error হলেও connection বন্ধ হবে
  }
}

main().catch(console.error);
```

আরেকটি terminal-এ চালাও:

```bash
node test-client.js
```

```text
Reply: Microservice is Active
```

App-এর terminal-এ দেখবে: `Microservice received { from: 'test-client' }`

---

## ৭. Output screenshot

<img width="740" height="146" alt="Expected response" src="https://github.com/user-attachments/assets/6f32f451-b82c-418b-9b7b-c50a70b981d6" />

---

## ৮. জেনে রাখো

- **Global pipe, guard, interceptor** TCP handler-এ নিজে থেকে কাজ করে না। লাগলে `connectMicroservice(options, { inheritAppConfig: true })` দাও।
- অন্য container থেকে connect করতে হলে TCP options-এ `host: '0.0.0.0'` দাও।
- TCP port public রাখবে না, এতে নিজে থেকে কোনো authentication নেই।
- `3000` port ব্যস্ত থাকলে অন্য port দাও।
