# Общее описание

## Микросервис аутентификации с использованием Identity Server 4

https://gitverse.ru/alexeychalenko/psy-assist-platform-identity

В микросервисе аутентификации используется Identity Server 4 для управления токенами доступа и авторизации пользователей. Он регистрируется в AddIdentityServer, где задается его конфигурация (клиенты, ресурсы, скоупы). Также добавлена кастомная валидация токенов, которая проверяет наличие роли в токене. Микросервис размещен в облачном контейнере и использует настройки Kestrel и CORS для управления запросами и доступа.

* Настройка Kestrel: Конфигурация сервера для обработки HTTP-запросов.
* Настройка CORS: Управление политиками доступа для обеспечения безопасности запросов из различных источников.
* Identity Server 4: Управление конфигурацией клиентов, ресурсов и скоупов, а также кастомная валидация токенов для проверки ролей.

```mermaid
graph LR 
    subgraph "Микросервис аутентификации"

        WebApp -->  Kestrel["Настройка Kestrel"]
        Kestrel --> Cloud["`**cloud.ru**
        Настройка облачного контейнера`"]
        WebApp -->  Cors["Настройка CORS"]
        WebApp --> AddIdentityServer["Identity Server 4"]
        AddIdentityServer --> Config["`**Config** 
        Конфигурация клиентов,
        ресурсов, скоупов`"]
        AddIdentityServer --> CustomValidator["`**Role** 
        Кастомная валидация`"]

    end
```

## Пример использования Identity Server 4

https://gitverse.ru/alexeychalenko/UserService

В настройках WebApp указаны:

* **AddAuthentication**: Метод для настройки схемы аутентификации.
* **AddJwtBearer**: Настройка JWT Bearer, включающая указание Authority и правил валидации токена.
  * **AuthorityConfig**: URL удаленного Identity Server.
  * **TokenValidation**: Параметры валидации токена, включая проверку издателя, аудитории, срока действия и подписи.
* **AccountController**: Контроллер, содержащий методы для регистрации и логина.
  * **Register**: Создание нового пользователя в базе данных с помощью UserManager.
  * **Login**: Проверка учетных данных пользователя с помощью SignInManager и получение токена от Identity Server через HttpClient.
* **Any Controller**: Любой контроллер, который обрабатывает защищенные ресурсы.
* **SecureResource**: Защищенный ресурс, доступ к которому требует проверки токена.
* **Middleware**: Автоматическая проверка токена при доступе к защищенным ресурсам.
  
```mermaid
graph LR
    subgraph "UserService"
        WebApp["UserService"] --> AddAuthentication["AddAuthentication"]
        AddAuthentication --> AddJwtBearer["AddJwtBearer"]
        AddJwtBearer --> |Authority: cloud.ru| AuthorityConfig["Authority Configuration"]
        AddJwtBearer --> |TokenValidationParameters| TokenValidation["Token Validation Rules"]
        WebApp --> AccountController["AccountController"]
        WebApp --> AnyController
        AccountController --> Register["Register"]
        AccountController --> Login["Login"]
        Register --> UserManager["UserManager"]
        Login --> SignInManager["SignInManager"]
        Login --> HttpClient["HttpClient"]
        HttpClient --> IdentityServer["Identity Server 4"]
        IdentityServer --> |Midddleware:\nПроверка токена| WebApp
        AnyController --> SecureResource["Secure Resource"]
        SecureResource --> |Midddleware:\nПроверка токена| WebApp
    end
```
## Планы

* Перенос Пользователей и Ролей в микросервис:
  * Использование ASP Net Core Identity для хранения Пользователей и Ролей,
  * Перенос контроллеров,
  * Добавление защищенного доступа к ресурсам.
* Добавление RefreshToken.
  