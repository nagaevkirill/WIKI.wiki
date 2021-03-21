1. Включить в main.js CORS:
 import { NestFactory } from '@nestjs/core';
 import { AppModule } from './app.module';

 async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.enableCors();
  await app.listen(3000);
 }
 bootstrap();

2. Подключить модуль HttpModule:
 import { Module } from '@nestjs/common';
 import { AppController } from './app.controller';
 import { AppService } from './app.service';
 import { HttpModule } from '@nestjs/common';

 @Module({
  imports: [HttpModule],
  controllers: [AppController],
  providers: [AppService],
 })
 export class AppModule {}

3. Добавить в app.controller.ts HttpService:
`