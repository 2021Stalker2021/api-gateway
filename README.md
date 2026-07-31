# 🔀 API Gateway (Единая точка входа)

Инфраструктурный микросервис, выступающий в роли единой точки входа (API Gateway) для всей распределенной системы. Построен на базе асинхронного реактивного стека **Spring Cloud Gateway**, **Spring Boot 3.2.2** и **Java 21**.

Шлюз принимает внешние запросы клиентов на порту **`8080`** и перенаправляет их на внутренние сервисы бизнес-логики.

---

## 🛠️ Назначение и функционал

Сервис решает ключевые сквозные задачи всей распределенной архитектуры:
* **Маршрутизация запросов (Routing):** Перенаправление входящих HTTP-запросов клиентов на соответствующие внутренние микросервисы на основе путей (`Path`).
* **Балансировка нагрузки (Load Balancing):** Интеграция с Eureka Client позволяет шлюзу динамически распределять трафик между запущенными репликами сервисов по их именам через протокол `lb://`.
* **Безопасность (Security):** Изоляция внутренних микросервисов, скрывая их реальные порты от прямого доступа из внешней сети.

---

## 🗺️ Карта маршрутизации (API Routes)

Вся входящая маршрутизация трафика в экосистеме распределяется следующим образом:

| Внешний путь (Маска) | Назначение (Имя сервиса) | Протокол маршрутизации | Описание контракта |
| :--- | :--- | :--- | :--- |
| **`/users/**`** | `user-service` | `lb://user-service` | Управление профилями, авторизация и CRUD пользователей |
| **`/notifications/**`** | `notification-service` | `lb://notification-service` | Просмотр статусов отправки сообщений, история уведомлений |

---

## 💻 Технологический стек

* **Runtime:** Java 21 (LTS).
* **Core Framework:** Spring Boot 3.2.2 & Spring Cloud Gateway (под управлением высокопроизводительного Netty).
* **Service Discovery:** `spring-cloud-starter-netflix-eureka-client` для динамического поиска инстансов в сервис-локаторе.
* **Тестирование:** JUnit 5.

---

## ⚙️ Конфигурация окружения

Рабочие свойства шлюза настроены на взаимодействие с локальной инфраструктурой и Eureka:

```yaml
server:
  port: 8080

spring:
  application:
    name: api-gateway
  cloud:
    gateway:
      routes:
        - id: user-service-route
          uri: lb://user-service
          predicates:
            - Path=/users/**
        - id: notification-service-route
          uri: lb://notification-service
          predicates:
            - Path=/notifications/**

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

---

## 📂 Архитектурная структура шлюза

```text
api-gateway/
├── gradle/wrapper/            # Настройки сборщика Gradle Wrapper
└── src/
    ├── test/                  # Юнит-тесты и проверка конфигураций маршрутизации
    │   └── java/io/gsc/apigateway/
    │       └── ApiGatewayApplicationTests.java
    └── main/
        ├── resources/         # Настройки приложения (application.yml)
        └── java/io/gsc/apigateway/     
            └── ApiGatewayApplication.java  # Главный класс запуска шлюза и Netty-сервера
```

---

## 🚀 Команды для сборки и локального запуска

Для компиляции и сборки проекта требуется установленный **JDK 21**.

* **Сборка проекта в переносимый JAR-файл (без запуска тестов):**
  ```bash
  ./gradlew clean build -x test
  ```
* **Локальный запуск артефакта через терминал:**
  ```bash
  java -jar build/libs/api-gateway-0.0.1-SNAPSHOT.jar
  ```
* **Запуск тестов:**
  ```bash
  ./gradlew test
  ```
