# kafka-borker-on-docker

I'd like to notice that the following commands are executed on Docker Descktop installed on windows.

### To launch the container :

```
docker compose up -d
```

### Check that the broker is well launched :

Before creating our first topic, check that kafka is listening on port 9092

![alt text](images/image1.png)

### Create a topic :

We specify that we are using a single-node broker, which is why we set ```--partitions 1 --replication-factor 1```.

```
docker exec -it broker /opt/kafka/bin/kafka-topics.sh --create --topic my-first-topic --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1
```

### List the created topics :

```
docker exec -it broker /opt/kafka/bin/kafka-topics.sh --list --bootstrap-server localhost:9092
```

### Write (produce) a message to the topic :
Run a producer inside your container:

```
docker exec -it broker /opt/kafka/bin/kafka-console-producer.sh --broker-list localhost:9092 --topic my-first-topic
```

### Read (consume) messages from the topic :

Run a consumer inside the same container:

```
docker exec -it broker /opt/kafka/bin/kafka-console-consumer.sh  --bootstrap-server localhost:9092 --topic my-first-topic --from-beginning
```

To read only new messages (not from the beginning), just omit the ```--from-beginning```