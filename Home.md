# Chronos

Chronos is a lightweight, high-performance Java scheduling library. It provides a robust alternative to `ScheduledExecutorService` and Quartz, offering features like cron scheduling, retries, and jitter without external dependencies.

## Key Features

*   **Zero Dependencies**: Requires only Java 21+.
*   **Flexible Scheduling**: Supports Cron, Fixed Rate, Fixed Delay, and One-Shot.
*   **Resilience**: Built-in exponential backoff and jitter.
*   **Observability**: Task listeners and metrics/snapshots.

## Navigation

*   [Getting Started](https://github.com/frosxt/Chronos/wiki/Getting-Started) - Installation and basic usage.
*   [Core Concepts](https://github.com/frosxt/Chronos/wiki/Core-Concepts) - Understanding Schedulers, Tasks, and Triggers.
*   [Cron Syntax](https://github.com/frosxt/Chronos/wiki/Cron-Syntax) - Supported cron format and examples.
*   [Resilience Patterns](https://github.com/frosxt/Chronos/wiki/Resilience-Patterns) - Configuring retries and failure handling.
*   [Observability](https://github.com/frosxt/Chronos/wiki/Observability) - Monitoring your scheduler.