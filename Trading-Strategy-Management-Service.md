# Introduction
This service is designed to manage and consolidate trading strategies for different clients and scenarios. It handles three types of strategies:

Global Strategies: These are standard trading strategies downloaded from a marketplace, available to all users.
Local Strategies: These are strategies that are locally developed and shared among registered clients on the server.
Customer-Specific Strategies: Custom strategies tailored to meet the specific needs of individual clients.
The service uses an actor-based model where each strategy is processed independently. Upon receiving trading signals, actors are instantiated to apply the corresponding strategy. These actors make decisions—buy, sell, or hold—based on the logic of their respective strategies.

To ensure consistency, a consensus service consolidates decisions from multiple strategies, avoiding conflicts (e.g., one strategy suggesting a buy while another suggests a sell). The consensus service publishes the final decision as a public event, which can be consumed by other parts of the system.

The service architecture relies on:

Saga orchestration to manage the execution of strategies and actors.
Telemetry and metrics to log decisions, track performance, and monitor system behavior in real-time.

This system is built for scalability and flexibility, allowing the integration of new strategies and ensuring robust decision-making for diverse trading scenarios.

