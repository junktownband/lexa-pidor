# Практический проект - Orchid production platform

## Цель

Собрать учебный проект, который связывает весь roadmap в одну систему.

## Модули

- [ ] users
- [ ] auth
- [ ] products
- [ ] orders
- [ ] payments
- [ ] files
- [ ] notifications
- [ ] analytics
- [ ] admin

## Стек

- Frontend: [[React Next.js frontend]]
- Backend: [[Node.js backend]]
- API: [[REST API]]
- DB: [[PostgreSQL SQL]]
- Cache: [[Redis]]
- Queue: [[RabbitMQ]]
- Analytics: [[ClickHouse]]
- Worker: [[Go]]
- Deploy: [[Docker Linux Nginx]]
- Monitoring: [[Monitoring logs metrics]]
- Security: [[Security hardening]]

## Этапы

### 1. Каталог

- [ ] CRUD products
- [ ] Админка товаров
- [ ] Загрузка изображений
- [ ] Публичный каталог

### 2. Пользователи и доступ

- [ ] Регистрация
- [ ] Логин
- [ ] Роли
- [ ] Защищённые маршруты

### 3. Заказы

- [ ] Создание заказа
- [ ] Таблицы orders/order_items
- [ ] Статусы заказа
- [ ] История заказов

### 4. Очереди

- [ ] Событие order_created
- [ ] Email worker
- [ ] Retry
- [ ] Dead-letter queue

### 5. Аналитика

- [ ] product_viewed
- [ ] order_created
- [ ] ClickHouse events
- [ ] Dashboard

### 6. Продакшен

- [ ] Docker compose
- [ ] Nginx
- [ ] HTTPS
- [ ] Logs
- [ ] Metrics
- [ ] Backups
