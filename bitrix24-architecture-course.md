# Комплексный курс по архитектуре решений для Битрикс24

## Содержание

1. [Введение в Битрикс24 API](#введение)
2. [REST API: Лимиты и ограничения](#rest-api-лимиты)
3. [Локальный API](#локальный-api)
4. [Архитектурные паттерны](#архитектурные-паттерны)
5. [Работа с лимитами REST API](#работа-с-лимитами)
6. [Паттерны интеграции](#паттерны-интеграции)
7. [Обработка ошибок и отказоустойчивость](#обработка-ошибок)
8. [Оптимизация производительности](#оптимизация)
9. [Безопасность](#безопасность)
10. [Примеры реализации](#примеры)
11. [Лучшие практики](#лучшие-практики)

---

## Введение

### Что такое Битрикс24?

Битрикс24 — это облачная платформа для управления бизнес-процессами, которая предоставляет два основных способа взаимодействия с системой:

- **REST API** — для облачных и внешних приложений
- **Локальный API** — для коробочной версии и модулей

### Когда использовать REST API?

- Интеграция внешних сервисов
- Мобильные приложения
- Веб-приложения вне Битрикс24
- Облачная версия Битрикс24

### Когда использовать Локальный API?

- Коробочная версия Битрикс24
- Модули и расширения
- Высоконагруженные операции
- Нет лимитов на запросы

---

## REST API: Лимиты и ограничения

### Основные лимиты

Битрикс24 REST API имеет следующие ограничения:

1. **Лимит на количество запросов**
   - Облачная версия: 2 запроса в секунду (120 в минуту)
   - Коробочная версия: настраивается администратором
   - При превышении: ошибка `QUERY_LIMIT_EXCEEDED`

2. **Лимит на время выполнения**
   - Максимальное время выполнения: 60 секунд
   - При превышении: timeout

3. **Лимит на размер данных**
   - Максимальный размер запроса: 32 МБ
   - Максимальный размер ответа: 32 МБ

4. **Лимит на batch-запросы**
   - Максимум 50 команд в одном batch
   - Batch не увеличивает лимит времени

### Понимание квот

```
Квота = количество доступных запросов в текущем временном окне
```

**Пример:**
```json
{
  "result": {...},
  "time": {
    "start": 1234567890.123,
    "finish": 1234567890.456,
    "duration": 0.333,
    "processing": 0.123,
    "date_start": "2024-01-01T12:00:00+03:00",
    "date_finish": "2024-01-01T12:00:00+03:00"
  }
}
```

---

## Локальный API

### Преимущества

- ✅ Нет лимитов на запросы
- ✅ Быстрое выполнение
- ✅ Прямой доступ к БД
- ✅ Возможность использования транзакций

### Недостатки

- ❌ Только для коробочной версии
- ❌ Требует серверного доступа
- ❌ Сложнее в развертывании

### Основные компоненты

```php
// Подключение API
require_once($_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php');

// Проверка модуля
if (!\Bitrix\Main\Loader::includeModule('crm')) {
    die('Модуль CRM не установлен');
}

// Работа с API
$result = \Bitrix\Crm\LeadTable::getList([
    'select' => ['ID', 'TITLE', 'NAME'],
    'filter' => ['STATUS_ID' => 'NEW'],
    'limit' => 10
]);
```

---

## Архитектурные паттерны

### 1. Repository Pattern (Репозиторий)

**Зачем?** Изолирует логику работы с данными от бизнес-логики.

**Пример:**

```php
interface LeadRepositoryInterface
{
    public function findById(int $id): ?Lead;
    public function findAll(array $filter = []): array;
    public function save(Lead $lead): bool;
    public function delete(int $id): bool;
}

class Bitrix24LeadRepository implements LeadRepositoryInterface
{
    private $client; // REST или локальный API

    public function __construct(Bitrix24ClientInterface $client)
    {
        $this->client = $client;
    }

    public function findById(int $id): ?Lead
    {
        $result = $this->client->call('crm.lead.get', ['ID' => $id]);
        return $result ? new Lead($result) : null;
    }

    public function findAll(array $filter = []): array
    {
        $results = $this->client->call('crm.lead.list', [
            'filter' => $filter,
            'select' => ['*']
        ]);

        return array_map(fn($data) => new Lead($data), $results);
    }
}
```

**Преимущества:**
- Легко тестировать (можно создать mock)
- Можно переключаться между REST и локальным API
- Чистая архитектура

### 2. Service Layer (Слой сервисов)

**Зачем?** Содержит бизнес-логику приложения.

**Пример:**

```php
class LeadService
{
    private $repository;
    private $logger;

    public function __construct(
        LeadRepositoryInterface $repository,
        LoggerInterface $logger
    ) {
        $this->repository = $repository;
        $this->logger = $logger;
    }

    public function createLeadFromForm(array $formData): Lead
    {
        // Валидация
        $this->validateFormData($formData);

        // Создание объекта
        $lead = new Lead([
            'TITLE' => $formData['title'],
            'NAME' => $formData['name'],
            'EMAIL' => $formData['email'],
            'PHONE' => $formData['phone']
        ]);

        // Сохранение
        if (!$this->repository->save($lead)) {
            $this->logger->error('Failed to save lead', $formData);
            throw new LeadCreationException('Не удалось создать лид');
        }

        $this->logger->info('Lead created', ['id' => $lead->getId()]);

        return $lead;
    }

    private function validateFormData(array $data): void
    {
        if (empty($data['title'])) {
            throw new ValidationException('Title is required');
        }

        if (empty($data['email']) && empty($data['phone'])) {
            throw new ValidationException('Email or phone is required');
        }
    }
}
```

### 3. Factory Pattern (Фабрика)

**Зачем?** Создает объекты без указания конкретного класса.

**Пример:**

```php
class Bitrix24ClientFactory
{
    public static function create(array $config): Bitrix24ClientInterface
    {
        if ($config['type'] === 'rest') {
            return new RestClient(
                $config['webhook_url'],
                $config['user_id']
            );
        }

        if ($config['type'] === 'local') {
            return new LocalClient();
        }

        throw new InvalidArgumentException('Unknown client type');
    }
}

// Использование
$client = Bitrix24ClientFactory::create([
    'type' => 'rest',
    'webhook_url' => 'https://your-domain.bitrix24.ru/rest/1/webhook/',
    'user_id' => 1
]);
```

### 4. Adapter Pattern (Адаптер)

**Зачем?** Позволяет использовать разные API с единым интерфейсом.

**Пример:**

```php
interface Bitrix24ClientInterface
{
    public function call(string $method, array $params = []): array;
    public function batch(array $commands): array;
}

// REST API адаптер
class RestClient implements Bitrix24ClientInterface
{
    private $webhookUrl;

    public function call(string $method, array $params = []): array
    {
        $url = $this->webhookUrl . $method;
        $response = $this->httpClient->post($url, $params);
        return json_decode($response, true)['result'];
    }

    public function batch(array $commands): array
    {
        return $this->call('batch', ['cmd' => $commands]);
    }
}

// Локальный API адаптер
class LocalClient implements Bitrix24ClientInterface
{
    public function call(string $method, array $params = []): array
    {
        // Парсинг метода: crm.lead.get -> CRM, Lead, Get
        [$module, $entity, $action] = $this->parseMethod($method);

        // Вызов локального API
        return $this->executeLocalCall($module, $entity, $action, $params);
    }

    public function batch(array $commands): array
    {
        // Выполнение команд последовательно
        $results = [];
        foreach ($commands as $key => $command) {
            $results[$key] = $this->call($command['method'], $command['params']);
        }
        return $results;
    }
}
```

---

## Работа с лимитами

### Стратегия 1: Rate Limiting (Ограничение скорости)

**Суть:** Контролируем количество запросов в секунду.

**Реализация:**

```php
class RateLimiter
{
    private $maxRequestsPerSecond;
    private $requests = [];

    public function __construct(int $maxRequestsPerSecond = 2)
    {
        $this->maxRequestsPerSecond = $maxRequestsPerSecond;
    }

    public function throttle(): void
    {
        $now = microtime(true);

        // Удаляем старые запросы (старше 1 секунды)
        $this->requests = array_filter(
            $this->requests,
            fn($time) => ($now - $time) < 1
        );

        // Если превышен лимит, ждем
        if (count($this->requests) >= $this->maxRequestsPerSecond) {
            $oldestRequest = min($this->requests);
            $sleepTime = 1 - ($now - $oldestRequest);

            if ($sleepTime > 0) {
                usleep($sleepTime * 1000000);
            }
        }

        $this->requests[] = microtime(true);
    }
}

// Использование
$rateLimiter = new RateLimiter(2); // 2 запроса в секунду

foreach ($items as $item) {
    $rateLimiter->throttle();
    $client->call('crm.lead.add', $item);
}
```

### Стратегия 2: Batch Requests (Пакетные запросы)

**Суть:** Объединяем несколько запросов в один.

**Реализация:**

```php
class BatchProcessor
{
    private $client;
    private $batchSize;

    public function __construct(
        Bitrix24ClientInterface $client,
        int $batchSize = 50
    ) {
        $this->client = $client;
        $this->batchSize = $batchSize;
    }

    public function processInBatches(array $items, callable $callback): array
    {
        $results = [];
        $batches = array_chunk($items, $this->batchSize);

        foreach ($batches as $batch) {
            $commands = [];

            foreach ($batch as $index => $item) {
                $commands["cmd_$index"] = $callback($item);
            }

            $batchResults = $this->client->batch($commands);
            $results = array_merge($results, $batchResults);

            // Пауза между батчами
            sleep(1);
        }

        return $results;
    }
}

// Использование
$processor = new BatchProcessor($client);

$leads = [
    ['TITLE' => 'Lead 1', 'NAME' => 'John'],
    ['TITLE' => 'Lead 2', 'NAME' => 'Jane'],
    // ... еще 100 лидов
];

$results = $processor->processInBatches($leads, function($lead) {
    return [
        'method' => 'crm.lead.add',
        'params' => ['fields' => $lead]
    ];
});
```

### Стратегия 3: Queue Pattern (Очередь)

**Суть:** Обрабатываем запросы асинхронно через очередь.

**Реализация:**

```php
// Простая очередь на основе файлов
class SimpleQueue
{
    private $queueDir;

    public function __construct(string $queueDir)
    {
        $this->queueDir = $queueDir;
        if (!is_dir($queueDir)) {
            mkdir($queueDir, 0755, true);
        }
    }

    public function push(string $method, array $params): void
    {
        $job = [
            'method' => $method,
            'params' => $params,
            'created_at' => time()
        ];

        $filename = $this->queueDir . '/' . uniqid() . '.json';
        file_put_contents($filename, json_encode($job));
    }

    public function pop(): ?array
    {
        $files = glob($this->queueDir . '/*.json');

        if (empty($files)) {
            return null;
        }

        sort($files); // Обработка в порядке создания
        $file = $files[0];

        $job = json_decode(file_get_contents($file), true);
        unlink($file);

        return $job;
    }
}

// Worker для обработки очереди
class QueueWorker
{
    private $queue;
    private $client;
    private $rateLimiter;

    public function __construct(
        SimpleQueue $queue,
        Bitrix24ClientInterface $client,
        RateLimiter $rateLimiter
    ) {
        $this->queue = $queue;
        $this->client = $client;
        $this->rateLimiter = $rateLimiter;
    }

    public function work(): void
    {
        while (true) {
            $job = $this->queue->pop();

            if (!$job) {
                sleep(1); // Ждем новые задачи
                continue;
            }

            try {
                $this->rateLimiter->throttle();
                $this->client->call($job['method'], $job['params']);
                echo "Processed: {$job['method']}\n";
            } catch (Exception $e) {
                echo "Error: {$e->getMessage()}\n";
                // Можно вернуть в очередь или записать в лог ошибок
            }
        }
    }
}

// Использование
$queue = new SimpleQueue('/var/queue/bitrix24');
$worker = new QueueWorker($queue, $client, new RateLimiter(2));

// Добавление в очередь
$queue->push('crm.lead.add', ['fields' => ['TITLE' => 'New Lead']]);

// Запуск worker (в отдельном процессе)
// php worker.php
// $worker->work();
```

### Стратегия 4: Exponential Backoff (Экспоненциальная задержка)

**Суть:** При ошибке повторяем запрос с увеличивающейся задержкой.

**Реализация:**

```php
class RetryHandler
{
    private $maxRetries;
    private $baseDelay;

    public function __construct(int $maxRetries = 5, float $baseDelay = 1.0)
    {
        $this->maxRetries = $maxRetries;
        $this->baseDelay = $baseDelay;
    }

    public function retry(callable $callback)
    {
        $attempt = 0;

        while ($attempt < $this->maxRetries) {
            try {
                return $callback();
            } catch (QueryLimitExceededException $e) {
                $attempt++;

                if ($attempt >= $this->maxRetries) {
                    throw $e;
                }

                // Экспоненциальная задержка: 1s, 2s, 4s, 8s, 16s
                $delay = $this->baseDelay * pow(2, $attempt - 1);

                echo "Rate limit exceeded. Retry $attempt/$this->maxRetries in {$delay}s\n";
                sleep($delay);
            }
        }
    }
}

// Использование
$retryHandler = new RetryHandler(5, 1.0);

$result = $retryHandler->retry(function() use ($client) {
    return $client->call('crm.lead.list', ['filter' => ['STATUS_ID' => 'NEW']]);
});
```

---

## Паттерны интеграции

### 1. Webhook Handler (Обработчик вебхуков)

**Суть:** Получаем события от Битрикс24 в реальном времени.

**Реализация:**

```php
class WebhookHandler
{
    private $handlers = [];
    private $logger;

    public function __construct(LoggerInterface $logger)
    {
        $this->logger = $logger;
    }

    public function registerHandler(string $event, callable $handler): void
    {
        $this->handlers[$event][] = $handler;
    }

    public function handle(array $webhookData): void
    {
        $event = $webhookData['event'] ?? null;

        if (!$event) {
            $this->logger->warning('Webhook without event', $webhookData);
            return;
        }

        $this->logger->info("Webhook received: $event", $webhookData);

        if (!isset($this->handlers[$event])) {
            $this->logger->warning("No handler for event: $event");
            return;
        }

        foreach ($this->handlers[$event] as $handler) {
            try {
                $handler($webhookData);
            } catch (Exception $e) {
                $this->logger->error("Handler error: {$e->getMessage()}", [
                    'event' => $event,
                    'exception' => $e
                ]);
            }
        }
    }
}

// Использование
$webhookHandler = new WebhookHandler($logger);

// Регистрация обработчиков
$webhookHandler->registerHandler('ONCRMLEADADD', function($data) {
    $leadId = $data['data']['FIELDS']['ID'];
    echo "New lead created: $leadId\n";
    // Логика обработки нового лида
});

$webhookHandler->registerHandler('ONCRMDEALUPDATE', function($data) {
    $dealId = $data['data']['FIELDS']['ID'];
    echo "Deal updated: $dealId\n";
    // Логика обработки обновления сделки
});

// Обработка входящего вебхука
$webhookData = json_decode(file_get_contents('php://input'), true);
$webhookHandler->handle($webhookData);
```

### 2. Sync Pattern (Синхронизация данных)

**Суть:** Синхронизируем данные между Битрикс24 и внешней системой.

**Реализация:**

```php
class SyncService
{
    private $bitrix24Repository;
    private $externalRepository;
    private $logger;

    public function __construct(
        LeadRepositoryInterface $bitrix24Repository,
        ExternalRepositoryInterface $externalRepository,
        LoggerInterface $logger
    ) {
        $this->bitrix24Repository = $bitrix24Repository;
        $this->externalRepository = $externalRepository;
        $this->logger = $logger;
    }

    public function syncLeadsFromExternal(): void
    {
        // Получаем данные из внешней системы
        $externalLeads = $this->externalRepository->getUpdatedLeads();

        foreach ($externalLeads as $externalLead) {
            try {
                // Проверяем, существует ли лид в Битрикс24
                $existingLead = $this->findByExternalId($externalLead->getExternalId());

                if ($existingLead) {
                    // Обновляем
                    $this->updateLead($existingLead, $externalLead);
                } else {
                    // Создаем новый
                    $this->createLead($externalLead);
                }

                // Отмечаем как синхронизированный
                $this->externalRepository->markAsSynced($externalLead->getId());

            } catch (Exception $e) {
                $this->logger->error('Sync error', [
                    'external_id' => $externalLead->getId(),
                    'error' => $e->getMessage()
                ]);
            }
        }
    }

    private function findByExternalId(string $externalId): ?Lead
    {
        $leads = $this->bitrix24Repository->findAll([
            'UF_EXTERNAL_ID' => $externalId
        ]);

        return $leads[0] ?? null;
    }

    private function updateLead(Lead $bitrixLead, ExternalLead $externalLead): void
    {
        $bitrixLead->setTitle($externalLead->getTitle());
        $bitrixLead->setEmail($externalLead->getEmail());

        $this->bitrix24Repository->save($bitrixLead);

        $this->logger->info('Lead updated', [
            'id' => $bitrixLead->getId(),
            'external_id' => $externalLead->getExternalId()
        ]);
    }

    private function createLead(ExternalLead $externalLead): void
    {
        $lead = new Lead([
            'TITLE' => $externalLead->getTitle(),
            'EMAIL' => $externalLead->getEmail(),
            'UF_EXTERNAL_ID' => $externalLead->getExternalId()
        ]);

        $this->bitrix24Repository->save($lead);

        $this->logger->info('Lead created', [
            'external_id' => $externalLead->getExternalId()
        ]);
    }
}
```

### 3. Event Sourcing (События)

**Суть:** Храним все изменения как последовательность событий.

**Реализация:**

```php
interface Event
{
    public function getEventName(): string;
    public function getEventData(): array;
    public function getOccurredAt(): DateTime;
}

class LeadCreatedEvent implements Event
{
    private $leadId;
    private $leadData;
    private $occurredAt;

    public function __construct(int $leadId, array $leadData)
    {
        $this->leadId = $leadId;
        $this->leadData = $leadData;
        $this->occurredAt = new DateTime();
    }

    public function getEventName(): string
    {
        return 'lead.created';
    }

    public function getEventData(): array
    {
        return [
            'lead_id' => $this->leadId,
            'data' => $this->leadData
        ];
    }

    public function getOccurredAt(): DateTime
    {
        return $this->occurredAt;
    }
}

class EventStore
{
    private $events = [];

    public function append(Event $event): void
    {
        $this->events[] = [
            'name' => $event->getEventName(),
            'data' => $event->getEventData(),
            'occurred_at' => $event->getOccurredAt()->format('Y-m-d H:i:s')
        ];

        // Здесь можно сохранять в БД
        $this->saveToDatabase($event);
    }

    public function getEvents(string $eventName = null): array
    {
        if ($eventName) {
            return array_filter(
                $this->events,
                fn($e) => $e['name'] === $eventName
            );
        }

        return $this->events;
    }

    private function saveToDatabase(Event $event): void
    {
        // Сохранение в БД
    }
}

// Использование
$eventStore = new EventStore();

// При создании лида
$lead = $leadService->createLead($formData);
$eventStore->append(new LeadCreatedEvent($lead->getId(), $lead->toArray()));

// Позже можно восстановить состояние из событий
$events = $eventStore->getEvents('lead.created');
```

---

## Обработка ошибок

### Типы ошибок в Битрикс24 API

1. **QUERY_LIMIT_EXCEEDED** — превышен лимит запросов
2. **INVALID_REQUEST** — неверный запрос
3. **EXPIRED_TOKEN** — токен истек
4. **ACCESS_DENIED** — нет доступа
5. **NOT_FOUND** — ресурс не найден

### Обработка ошибок

```php
class Bitrix24Exception extends Exception {}
class QueryLimitExceededException extends Bitrix24Exception {}
class InvalidRequestException extends Bitrix24Exception {}
class ExpiredTokenException extends Bitrix24Exception {}
class AccessDeniedException extends Bitrix24Exception {}
class NotFoundException extends Bitrix24Exception {}

class ErrorHandler
{
    public static function handleApiError(array $error): void
    {
        $code = $error['error'] ?? 'UNKNOWN_ERROR';
        $message = $error['error_description'] ?? 'Unknown error';

        switch ($code) {
            case 'QUERY_LIMIT_EXCEEDED':
                throw new QueryLimitExceededException($message);

            case 'INVALID_REQUEST':
                throw new InvalidRequestException($message);

            case 'EXPIRED_TOKEN':
                throw new ExpiredTokenException($message);

            case 'ACCESS_DENIED':
                throw new AccessDeniedException($message);

            case 'NOT_FOUND':
                throw new NotFoundException($message);

            default:
                throw new Bitrix24Exception("$code: $message");
        }
    }
}

// Использование в клиенте
class RestClient implements Bitrix24ClientInterface
{
    public function call(string $method, array $params = []): array
    {
        $response = $this->makeRequest($method, $params);

        if (isset($response['error'])) {
            ErrorHandler::handleApiError($response);
        }

        return $response['result'] ?? [];
    }
}
```

### Circuit Breaker Pattern (Автоматический выключатель)

**Суть:** Предотвращаем каскадные сбои при недоступности API.

```php
class CircuitBreaker
{
    const STATE_CLOSED = 'closed';      // Нормальная работа
    const STATE_OPEN = 'open';          // API недоступен
    const STATE_HALF_OPEN = 'half_open'; // Проверка восстановления

    private $state = self::STATE_CLOSED;
    private $failureCount = 0;
    private $failureThreshold;
    private $timeout;
    private $lastFailureTime;

    public function __construct(int $failureThreshold = 5, int $timeout = 60)
    {
        $this->failureThreshold = $failureThreshold;
        $this->timeout = $timeout;
    }

    public function call(callable $callback)
    {
        if ($this->state === self::STATE_OPEN) {
            if (time() - $this->lastFailureTime > $this->timeout) {
                $this->state = self::STATE_HALF_OPEN;
            } else {
                throw new Exception('Circuit breaker is OPEN');
            }
        }

        try {
            $result = $callback();
            $this->onSuccess();
            return $result;
        } catch (Exception $e) {
            $this->onFailure();
            throw $e;
        }
    }

    private function onSuccess(): void
    {
        $this->failureCount = 0;
        $this->state = self::STATE_CLOSED;
    }

    private function onFailure(): void
    {
        $this->failureCount++;
        $this->lastFailureTime = time();

        if ($this->failureCount >= $this->failureThreshold) {
            $this->state = self::STATE_OPEN;
        }
    }

    public function getState(): string
    {
        return $this->state;
    }
}

// Использование
$circuitBreaker = new CircuitBreaker(5, 60);

try {
    $result = $circuitBreaker->call(function() use ($client) {
        return $client->call('crm.lead.list');
    });
} catch (Exception $e) {
    echo "Error: {$e->getMessage()}\n";
    echo "Circuit state: {$circuitBreaker->getState()}\n";
}
```

---

## Оптимизация производительности

### 1. Кэширование

```php
class CachedBitrix24Client implements Bitrix24ClientInterface
{
    private $client;
    private $cache;
    private $ttl;

    public function __construct(
        Bitrix24ClientInterface $client,
        CacheInterface $cache,
        int $ttl = 3600
    ) {
        $this->client = $client;
        $this->cache = $cache;
        $this->ttl = $ttl;
    }

    public function call(string $method, array $params = []): array
    {
        // Генерируем ключ кэша
        $cacheKey = $this->getCacheKey($method, $params);

        // Проверяем кэш
        if ($this->cache->has($cacheKey)) {
            return $this->cache->get($cacheKey);
        }

        // Вызываем API
        $result = $this->client->call($method, $params);

        // Сохраняем в кэш
        $this->cache->set($cacheKey, $result, $this->ttl);

        return $result;
    }

    private function getCacheKey(string $method, array $params): string
    {
        return 'bitrix24:' . $method . ':' . md5(json_encode($params));
    }

    public function batch(array $commands): array
    {
        return $this->client->batch($commands);
    }
}

// Простой файловый кэш
class FileCache implements CacheInterface
{
    private $cacheDir;

    public function __construct(string $cacheDir)
    {
        $this->cacheDir = $cacheDir;
    }

    public function has(string $key): bool
    {
        $file = $this->getFilePath($key);

        if (!file_exists($file)) {
            return false;
        }

        $data = unserialize(file_get_contents($file));

        if ($data['expires_at'] < time()) {
            unlink($file);
            return false;
        }

        return true;
    }

    public function get(string $key)
    {
        $file = $this->getFilePath($key);
        $data = unserialize(file_get_contents($file));
        return $data['value'];
    }

    public function set(string $key, $value, int $ttl): void
    {
        $file = $this->getFilePath($key);
        $data = [
            'value' => $value,
            'expires_at' => time() + $ttl
        ];

        file_put_contents($file, serialize($data));
    }

    private function getFilePath(string $key): string
    {
        return $this->cacheDir . '/' . md5($key) . '.cache';
    }
}
```

### 2. Lazy Loading (Ленивая загрузка)

```php
class LazyLead
{
    private $id;
    private $client;
    private $data;
    private $loaded = false;

    public function __construct(int $id, Bitrix24ClientInterface $client)
    {
        $this->id = $id;
        $this->client = $client;
    }

    private function load(): void
    {
        if ($this->loaded) {
            return;
        }

        $this->data = $this->client->call('crm.lead.get', ['ID' => $this->id]);
        $this->loaded = true;
    }

    public function getTitle(): string
    {
        $this->load();
        return $this->data['TITLE'];
    }

    public function getEmail(): string
    {
        $this->load();
        return $this->data['EMAIL'][0]['VALUE'] ?? '';
    }
}

// Использование
$lead = new LazyLead(123, $client);

// Данные еще не загружены
echo $lead->getTitle(); // Загрузка происходит только здесь
```

### 3. Параллельные запросы

```php
class ParallelBatchClient
{
    private $client;

    public function __construct(Bitrix24ClientInterface $client)
    {
        $this->client = $client;
    }

    public function callParallel(array $calls): array
    {
        $commands = [];

        foreach ($calls as $key => $call) {
            $commands[$key] = [
                'method' => $call['method'],
                'params' => $call['params'] ?? []
            ];
        }

        // Batch вызов выполняет запросы параллельно на стороне Битрикс24
        return $this->client->batch($commands);
    }
}

// Использование
$parallelClient = new ParallelBatchClient($client);

$results = $parallelClient->callParallel([
    'leads' => ['method' => 'crm.lead.list'],
    'deals' => ['method' => 'crm.deal.list'],
    'contacts' => ['method' => 'crm.contact.list']
]);

$leads = $results['leads'];
$deals = $results['deals'];
$contacts = $results['contacts'];
```

### 4. Выборочная загрузка полей

```php
class OptimizedLeadRepository
{
    private $client;

    public function findAllOptimized(array $fields = ['ID', 'TITLE']): array
    {
        // Загружаем только нужные поля
        $results = $this->client->call('crm.lead.list', [
            'select' => $fields,
            'filter' => ['STATUS_ID' => 'NEW']
        ]);

        return array_map(fn($data) => new Lead($data), $results);
    }
}

// Вместо загрузки всех полей
$leads = $repository->findAll(); // Загружает ВСЕ поля

// Загружаем только нужные
$leads = $repository->findAllOptimized(['ID', 'TITLE', 'NAME']); // Быстрее!
```

---

## Безопасность

### 1. Защита токенов и webhook URL

```php
class SecureConfig
{
    private $config;

    public function __construct(string $configFile)
    {
        if (!file_exists($configFile)) {
            throw new Exception("Config file not found");
        }

        $this->config = json_decode(file_get_contents($configFile), true);
    }

    public function get(string $key): ?string
    {
        return $this->config[$key] ?? null;
    }
}

// config.json (не коммитим в git!)
/*
{
    "webhook_url": "https://your-domain.bitrix24.ru/rest/1/xxxxx/",
    "user_id": 1
}
*/

// .gitignore
/*
config.json
*/

// Использование
$config = new SecureConfig(__DIR__ . '/config.json');
$client = new RestClient($config->get('webhook_url'));
```

### 2. Валидация входящих данных

```php
class InputValidator
{
    public static function validateLeadData(array $data): array
    {
        $errors = [];

        // Обязательные поля
        if (empty($data['TITLE'])) {
            $errors[] = 'Title is required';
        }

        // Валидация email
        if (!empty($data['EMAIL']) && !filter_var($data['EMAIL'], FILTER_VALIDATE_EMAIL)) {
            $errors[] = 'Invalid email format';
        }

        // Валидация телефона
        if (!empty($data['PHONE']) && !preg_match('/^\+?[0-9\s\-\(\)]+$/', $data['PHONE'])) {
            $errors[] = 'Invalid phone format';
        }

        // Санитизация
        $sanitized = [
            'TITLE' => htmlspecialchars($data['TITLE'] ?? '', ENT_QUOTES),
            'NAME' => htmlspecialchars($data['NAME'] ?? '', ENT_QUOTES),
            'EMAIL' => filter_var($data['EMAIL'] ?? '', FILTER_SANITIZE_EMAIL),
            'PHONE' => preg_replace('/[^0-9\+\-\(\)\s]/', '', $data['PHONE'] ?? '')
        ];

        if (!empty($errors)) {
            throw new ValidationException(implode(', ', $errors));
        }

        return $sanitized;
    }
}

// Использование
try {
    $validatedData = InputValidator::validateLeadData($_POST);
    $lead = $leadService->createLead($validatedData);
} catch (ValidationException $e) {
    echo "Validation error: {$e->getMessage()}";
}
```

### 3. Защита от SQL Injection (для локального API)

```php
// ПЛОХО - уязвимо к SQL injection
$leadId = $_GET['id'];
$query = "SELECT * FROM b_crm_lead WHERE ID = $leadId";

// ХОРОШО - используем параметризованные запросы
$leadId = (int)$_GET['id'];
$result = \Bitrix\Crm\LeadTable::getList([
    'filter' => ['=ID' => $leadId]
]);
```

### 4. Rate Limiting на стороне приложения

```php
class SecurityRateLimiter
{
    private $maxRequestsPerMinute;
    private $storage;

    public function __construct(int $maxRequestsPerMinute = 60)
    {
        $this->maxRequestsPerMinute = $maxRequestsPerMinute;
        $this->storage = [];
    }

    public function checkLimit(string $identifier): bool
    {
        $now = time();
        $minute = floor($now / 60);

        $key = $identifier . ':' . $minute;

        if (!isset($this->storage[$key])) {
            $this->storage[$key] = 0;
        }

        $this->storage[$key]++;

        if ($this->storage[$key] > $this->maxRequestsPerMinute) {
            return false;
        }

        return true;
    }
}

// Использование
$rateLimiter = new SecurityRateLimiter(60);

$clientIp = $_SERVER['REMOTE_ADDR'];

if (!$rateLimiter->checkLimit($clientIp)) {
    http_response_code(429);
    die('Too many requests');
}

// Обработка запроса
```

---

## Примеры реализации

### Пример 1: Создание лида из веб-формы

```php
// index.php
require_once 'autoload.php';

// Конфигурация
$config = new SecureConfig(__DIR__ . '/config.json');

// Создание клиента
$client = new RestClient($config->get('webhook_url'));

// Добавляем rate limiting
$rateLimitedClient = new RateLimitedClient($client, new RateLimiter(2));

// Добавляем кэш
$cache = new FileCache(__DIR__ . '/cache');
$cachedClient = new CachedBitrix24Client($rateLimitedClient, $cache, 3600);

// Создание репозитория
$repository = new Bitrix24LeadRepository($cachedClient);

// Создание сервиса
$logger = new FileLogger(__DIR__ . '/logs/app.log');
$leadService = new LeadService($repository, $logger);

// Обработка формы
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    try {
        // Валидация
        $validatedData = InputValidator::validateLeadData($_POST);

        // Создание лида
        $lead = $leadService->createLeadFromForm($validatedData);

        echo json_encode([
            'success' => true,
            'lead_id' => $lead->getId()
        ]);

    } catch (ValidationException $e) {
        http_response_code(400);
        echo json_encode([
            'success' => false,
            'error' => $e->getMessage()
        ]);

    } catch (Exception $e) {
        http_response_code(500);
        echo json_encode([
            'success' => false,
            'error' => 'Internal server error'
        ]);

        $logger->error('Lead creation error', [
            'exception' => $e->getMessage()
        ]);
    }
}
```

### Пример 2: Массовый импорт лидов

```php
// import.php
require_once 'autoload.php';

// Настройка
$config = new SecureConfig(__DIR__ . '/config.json');
$client = new RestClient($config->get('webhook_url'));
$rateLimiter = new RateLimiter(2);
$batchProcessor = new BatchProcessor($client, 50);
$logger = new FileLogger(__DIR__ . '/logs/import.log');

// Чтение CSV файла
$csvFile = __DIR__ . '/leads.csv';
$leads = [];

if (($handle = fopen($csvFile, 'r')) !== false) {
    // Пропускаем заголовок
    fgetcsv($handle);

    while (($row = fgetcsv($handle)) !== false) {
        $leads[] = [
            'TITLE' => $row[0],
            'NAME' => $row[1],
            'EMAIL' => $row[2],
            'PHONE' => $row[3]
        ];
    }

    fclose($handle);
}

echo "Found " . count($leads) . " leads to import\n";

// Импорт через batch
try {
    $results = $batchProcessor->processInBatches($leads, function($lead) {
        return [
            'method' => 'crm.lead.add',
            'params' => ['fields' => $lead]
        ];
    });

    $successful = count(array_filter($results));

    echo "Imported: $successful/" . count($leads) . " leads\n";
    $logger->info("Import completed", [
        'total' => count($leads),
        'successful' => $successful
    ]);

} catch (Exception $e) {
    echo "Import error: {$e->getMessage()}\n";
    $logger->error('Import error', ['exception' => $e->getMessage()]);
}
```

### Пример 3: Синхронизация с внешней CRM

```php
// sync.php
require_once 'autoload.php';

// Настройка Битрикс24
$config = new SecureConfig(__DIR__ . '/config.json');
$bitrix24Client = new RestClient($config->get('webhook_url'));
$bitrix24Repository = new Bitrix24LeadRepository($bitrix24Client);

// Настройка внешней системы
$externalRepository = new ExternalCrmRepository($externalConfig);

// Создание сервиса синхронизации
$logger = new FileLogger(__DIR__ . '/logs/sync.log');
$syncService = new SyncService($bitrix24Repository, $externalRepository, $logger);

// Запуск синхронизации
echo "Starting sync...\n";

try {
    $syncService->syncLeadsFromExternal();
    echo "Sync completed successfully\n";

} catch (Exception $e) {
    echo "Sync error: {$e->getMessage()}\n";
    $logger->error('Sync error', ['exception' => $e->getMessage()]);
}
```

### Пример 4: Обработка вебхуков

```php
// webhook.php
require_once 'autoload.php';

$logger = new FileLogger(__DIR__ . '/logs/webhook.log');
$webhookHandler = new WebhookHandler($logger);

// Регистрация обработчиков
$webhookHandler->registerHandler('ONCRMLEADADD', function($data) use ($logger) {
    $leadId = $data['data']['FIELDS']['ID'];

    // Отправка уведомления в Slack
    $slackNotifier = new SlackNotifier(SLACK_WEBHOOK_URL);
    $slackNotifier->send("Новый лид создан: #$leadId");

    $logger->info('New lead notification sent', ['lead_id' => $leadId]);
});

$webhookHandler->registerHandler('ONCRMDEALUPDATE', function($data) use ($logger) {
    $dealId = $data['data']['FIELDS']['ID'];
    $stage = $data['data']['FIELDS']['STAGE_ID'];

    // Если сделка закрыта, отправляем в аналитику
    if ($stage === 'WON') {
        $analytics = new AnalyticsService();
        $analytics->trackDealWon($dealId);

        $logger->info('Deal won tracked', ['deal_id' => $dealId]);
    }
});

// Получение и обработка вебхука
$rawData = file_get_contents('php://input');
$webhookData = json_decode($rawData, true);

if ($webhookData) {
    $webhookHandler->handle($webhookData);
} else {
    http_response_code(400);
    echo 'Invalid webhook data';
}
```

---

## Лучшие практики

### 1. Всегда используйте Rate Limiting

```php
// ПЛОХО
foreach ($items as $item) {
    $client->call('crm.lead.add', $item);
}

// ХОРОШО
$rateLimiter = new RateLimiter(2);
foreach ($items as $item) {
    $rateLimiter->throttle();
    $client->call('crm.lead.add', $item);
}
```

### 2. Используйте Batch для множественных операций

```php
// ПЛОХО - 100 запросов
foreach ($leadIds as $id) {
    $lead = $client->call('crm.lead.get', ['ID' => $id]);
}

// ХОРОШО - 2 batch запроса (50 + 50)
$commands = [];
foreach ($leadIds as $index => $id) {
    $commands["lead_$index"] = [
        'method' => 'crm.lead.get',
        'params' => ['ID' => $id]
    ];
}

$results = $client->batch($commands);
```

### 3. Кэшируйте статические данные

```php
// ПЛОХО - каждый раз запрос к API
$statuses = $client->call('crm.status.list');

// ХОРОШО - кэшируем на 24 часа
$cacheKey = 'crm_statuses';
if (!$cache->has($cacheKey)) {
    $statuses = $client->call('crm.status.list');
    $cache->set($cacheKey, $statuses, 86400);
} else {
    $statuses = $cache->get($cacheKey);
}
```

### 4. Обрабатывайте ошибки корректно

```php
// ПЛОХО
$lead = $client->call('crm.lead.get', ['ID' => $id]);

// ХОРОШО
try {
    $lead = $client->call('crm.lead.get', ['ID' => $id]);
} catch (NotFoundException $e) {
    // Лид не найден
    return null;
} catch (QueryLimitExceededException $e) {
    // Превышен лимит - повторяем с задержкой
    sleep(2);
    return $this->getLead($id);
} catch (Bitrix24Exception $e) {
    // Логируем ошибку
    $logger->error('API error', ['exception' => $e->getMessage()]);
    throw $e;
}
```

### 5. Используйте выборочную загрузку полей

```php
// ПЛОХО - загружаем все поля (медленно)
$leads = $client->call('crm.lead.list');

// ХОРОШО - загружаем только нужные поля
$leads = $client->call('crm.lead.list', [
    'select' => ['ID', 'TITLE', 'NAME', 'STATUS_ID']
]);
```

### 6. Логируйте все важные операции

```php
class LeadService
{
    private $logger;

    public function createLead(array $data): Lead
    {
        $this->logger->info('Creating lead', ['data' => $data]);

        try {
            $lead = $this->repository->save(new Lead($data));

            $this->logger->info('Lead created', [
                'id' => $lead->getId(),
                'title' => $lead->getTitle()
            ]);

            return $lead;

        } catch (Exception $e) {
            $this->logger->error('Lead creation failed', [
                'data' => $data,
                'error' => $e->getMessage()
            ]);

            throw $e;
        }
    }
}
```

### 7. Используйте очереди для массовых операций

```php
// ПЛОХО - синхронная обработка
foreach ($items as $item) {
    $client->call('crm.lead.add', $item); // Может занять много времени
}
echo "Done!"; // Пользователь долго ждет

// ХОРОШО - асинхронная обработка через очередь
$queue = new SimpleQueue('/var/queue/bitrix24');
foreach ($items as $item) {
    $queue->push('crm.lead.add', ['fields' => $item]);
}
echo "Queued!"; // Пользователь сразу получает ответ

// Обработка в фоне (через cron или supervisor)
// php worker.php
```

### 8. Тестируйте код

```php
class LeadServiceTest extends TestCase
{
    public function testCreateLead()
    {
        // Создаем mock репозитория
        $repository = $this->createMock(LeadRepositoryInterface::class);
        $repository->expects($this->once())
            ->method('save')
            ->willReturn(new Lead(['ID' => 123]));

        // Создаем сервис
        $logger = new NullLogger();
        $service = new LeadService($repository, $logger);

        // Тестируем
        $lead = $service->createLeadFromForm([
            'title' => 'Test Lead',
            'email' => 'test@example.com'
        ]);

        $this->assertEquals(123, $lead->getId());
    }
}
```

### 9. Документируйте код

```php
/**
 * Создает лида из данных формы
 *
 * @param array $formData Данные формы
 *   - title: string (обязательно) - Название лида
 *   - name: string (опционально) - Имя контакта
 *   - email: string (опционально) - Email
 *   - phone: string (опционально) - Телефон
 *
 * @return Lead Созданный лид
 *
 * @throws ValidationException Если данные не прошли валидацию
 * @throws LeadCreationException Если не удалось создать лида
 */
public function createLeadFromForm(array $formData): Lead
{
    // ...
}
```

### 10. Используйте переменные окружения

```php
// .env файл
/*
BITRIX24_WEBHOOK_URL=https://your-domain.bitrix24.ru/rest/1/xxxxx/
BITRIX24_USER_ID=1
CACHE_DRIVER=file
CACHE_PATH=/var/cache/bitrix24
LOG_PATH=/var/log/bitrix24.log
*/

// Загрузка .env
class DotEnv
{
    public static function load(string $path): void
    {
        if (!file_exists($path)) {
            throw new Exception(".env file not found");
        }

        $lines = file($path, FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES);

        foreach ($lines as $line) {
            if (strpos($line, '#') === 0) {
                continue;
            }

            list($name, $value) = explode('=', $line, 2);
            putenv("$name=$value");
            $_ENV[$name] = $value;
        }
    }
}

// Использование
DotEnv::load(__DIR__ . '/.env');
$webhookUrl = getenv('BITRIX24_WEBHOOK_URL');
```

---

## Заключение

### Ключевые выводы

1. **REST API лимиты** — главная проблема при работе с Битрикс24
   - Используйте Rate Limiting
   - Применяйте Batch запросы
   - Кэшируйте данные
   - Используйте очереди для массовых операций

2. **Архитектурные паттерны** помогают создавать поддерживаемый код
   - Repository для работы с данными
   - Service Layer для бизнес-логики
   - Factory для создания объектов
   - Adapter для унификации API

3. **Обработка ошибок** критически важна
   - Всегда обрабатывайте исключения
   - Используйте retry с exponential backoff
   - Применяйте Circuit Breaker для отказоустойчивости

4. **Безопасность** превыше всего
   - Никогда не коммитьте токены и webhook URL
   - Валидируйте и санитизируйте входные данные
   - Используйте параметризованные запросы

5. **Производительность** влияет на пользовательский опыт
   - Кэшируйте статические данные
   - Используйте lazy loading
   - Загружайте только нужные поля
   - Применяйте параллельные запросы

### Дальнейшее изучение

- Официальная документация Битрикс24 REST API
- Примеры на GitHub
- Сообщество разработчиков Битрикс24

### Контрольный чеклист перед деплоем

- [ ] Токены и secrets в переменных окружения
- [ ] Rate limiting настроен
- [ ] Обработка всех типов ошибок
- [ ] Логирование важных операций
- [ ] Кэширование статических данных
- [ ] Валидация входных данных
- [ ] Тесты написаны и проходят
- [ ] Документация актуальна
- [ ] Мониторинг настроен
- [ ] Backup стратегия определена

---

**Автор:** Claude
**Версия:** 1.0
**Дата:** 2024
