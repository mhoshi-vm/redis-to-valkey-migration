helm install my-redis-release bitnami/redis --set architecture=standalone --set image.repository=bitnamilegacy/redis --version 17.0.7 -n redis-to-valkey-migration
