# booker-common-go

Общие пакеты для микросервисов BookingControl.

## Пакеты

- **kafka** - Kafka producer/consumer
- **redis** - Redis клиент с методами для holds
- **metrics** - Prometheus метрики и gRPC interceptors
- **tracing** - OpenTelemetry трейсинг

## Использование

```go
import (
    "github.com/bookingcontrol/booker-common-go/kafka"
    "github.com/bookingcontrol/booker-common-go/redis"
    "github.com/bookingcontrol/booker-common-go/metrics"
    "github.com/bookingcontrol/booker-common-go/tracing"
)
```

## Зависимости

- `github.com/bookingcontrol/booker-contracts-go` - Protobuf контракты
