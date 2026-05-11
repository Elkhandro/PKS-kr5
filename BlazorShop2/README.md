# BlazorShop

## Запуск

### 1. Запустить сервер (BlazorServer)
```
cd BlazorServer
dotnet run
```
Сервер запустится на http://localhost:5000
БД (SQLite файл shop.db) создастся автоматически.

### 2. Запустить клиент (BlazorClient) — в отдельном терминале
```
cd BlazorClient
dotnet run
```
Клиент откроется на http://localhost:5001 (или другом порту, смотри в терминале)

## Важно
Если сервер запустился на другом порту — поправь BaseAddress в BlazorClient/Program.cs:
```csharp
BaseAddress = new Uri("http://localhost:ПОРТ_СЕРВЕРА")
```

## Функциональность
- Просмотр списка товаров
- Добавление товара
- Редактирование товара
- Удаление с подтверждением
- Переключение светлой/тёмной темы (кнопка вверху)
- Данные хранятся в SQLite через Entity Framework Core
