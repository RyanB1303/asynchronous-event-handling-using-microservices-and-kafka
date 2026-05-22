# Kafka Basic Command

## Workflow 1 - Run Apache Kafka in Docker
run this command
```
docker compose -f kafka.yml up
```

## Workflow 3 - Creating topic
run this command
```
docker exec -it broker /opt/kafka/bin/kafka-topics.sh \
--bootstrap-server localhost:9092 \
--create \
--topic hello-world \
--partitions 1 \
--replication-factor 1 \
```

verify topic is exist
```
docker exec -it broker /opt/kafka/bin/kafka-topics.sh \
--bootstrap-server localhost:9092 \
--list
```

## Workflow 4 - Modify topic retention
run this command
```
docker exec -it broker /opt/kafka/bin/kafka-configs.sh \
--bootstrap-server localhost:9092 \
--entity-type topics \
--entity-name hello-world \
--alter \
--add-config retention.ms=259200000
```
verify config
```
docker exec -it broker /opt/kafka/bin/kafka-configs.sh \
--bootstrap-server localhost:9092 \
--entity-type topics \
--entity-name hello-world \
--describe
```

## Workflow 5 - Create additional Kafka topics
### order confirmed topic
```
docker exec -it broker /opt/kafka/bin/kafka-topics.sh \
--bootstrap-server localhost:9092 \
--create \
--topic order-confirmed \
--partitions 1 \
--replication-factor 1 \
```

### order picked and packed topic
```
docker exec -it broker /opt/kafka/bin/kafka-topics.sh \
--bootstrap-server localhost:9092 \
--create \
--topic order-packed \
--partitions 1 \
--replication-factor 1 \
```

### notification email
```
docker exec -it broker /opt/kafka/bin/kafka-topics.sh \
--bootstrap-server localhost:9092 \
--create \
--topic notification-email \
--partitions 1 \
--replication-factor 1 \
```

### event error
```
docker exec -it broker /opt/kafka/bin/kafka-topics.sh \
--bootstrap-server localhost:9092 \
--create \
--topic event-error \
--partitions 1 \
--replication-factor 1 \
```

verify topic is exists
```
docker exec -it broker /opt/kafka/bin/kafka-topics.sh \
--bootstrap-server localhost:9092 \
--list
```
