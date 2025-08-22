COMMIT:  commit 29fb8730f4c0
Here’s a **condensed step-by-step of what you did to install and run Kafka in WSL**, plus how to remove previous logs/IDs:

---

### 1. **Extract Kafka**

```bash
tar -xzf kafka_2.13-4.0.0.tgz     # unpack Kafka
rm -f kafka_2.13-4.0.0.tgz       # remove archive
cd kafka_2.13-4.0.0
```

### 2. **Clear old logs / cluster metadata**

```bash
rm -rf /tmp/kraft-combined-logs/*   # remove old KRaft logs
bin/kafka-topics.sh --delete --topic your-topic --bootstrap-server localhost:9092 #delete completely a topic and all its messages
#otherwise on start you will read old messages
```

### 3. **Generate new cluster ID**

```bash
KAFKA_CLUSTER_ID="$(bin/kafka-storage.sh random-uuid)"
```

### 4. **Format storage for the broker**

```bash
bin/kafka-storage.sh format --standalone -t $KAFKA_CLUSTER_ID -c config/server.properties
```

### 5. **Start Kafka broker**

```bash
bin/kafka-server-start.sh config/server.properties
```

* Broker listens on `localhost:9092`.
* Logs messages to `/tmp/kraft-combined-logs/`.

### 6. **Optional: Move your Kafka demo project into WSL**

```bash
mkdir -p ~/kafka-demo
cp -r /mnt/c/Users/Yakoti/kafka-demo/* ~/kafka-demo/
cd ~/kafka-demo
```

### 7. **Run Spring Boot producer**

```bash
mvn spring-boot:run -Dspring-boot.run.main-class=com.example.kafka_demo.KafkaApplication
```

### 8. **Consume messages from a topic**

```bash
bin/kafka-console-consumer.sh --topic amigoscode --from-beginning --bootstrap-server localhost:9092
```

---

**Notes / Short explanations:**

* `rm -rf /tmp/kraft-combined-logs/*` → deletes previous cluster IDs/logs so you can start fresh.
* `kafka-storage.sh format` → prepares log directories with the cluster ID.
* `spring-boot:run` → runs your producer app.
* `kafka-console-consumer.sh` → reads messages from Kafka topics.

