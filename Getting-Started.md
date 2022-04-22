### Firing up the `weapons-detector-yolo` service

1. Ensure you're in the `main` branch of `Weapons-Detector-WUPHF`:
`> git checkout main`

2. Configure your environment parameters in the current directory as a `.env` file:

`DEBUG=False`

`SECRET_KEY='vikrantsecretkey'`

`FLASK_HOST='0.0.0.0'`

`FLASK_PORT='5009'`

`KAFKA_SERVER='kafka:9093'`

`RESPONSE_TOPIC='REPORT_WEAPONS'`

`GROUP_ID='test-consumer-group'`

3. Start the `weapons-detector` Dockerized application.
`> start-app.sh`

![Setting-up-first-service](https://github.com/vikrantdeshpande09876/Weapons-Detector-WUPHF/tree/main/Documentation/Screenshots/Setting-up-first-service.gif)

<br><br>

### Firing up `kafka` and `wuphf-notification-sender` service

1. Switch into the Git branch called `wuphf-notification-sender`:
`> git checkout wuphf-notification-sender`

2. Start the `kafka` Docker container (it already contains `zookeeper` as a dependency so should run fine):
`> /kafka-dockerized/start-kafka.sh`

3. Configure your environment parameters in the current directory as a `.env` file:

`KAFKA_SERVER='kafka:9093'`

`REQUEST_TOPIC='REPORT_WEAPONS'`

`GROUP_ID='test-consumer-group'`

`SENDER_EMAIL='***your_outlook_email_address***'`

`SENDER_PASSWORD='***your_outlook_email_password***'`

`RECEIVER_EMAIL='vikdeshp@iu.edu'`

4. Start the `wuphf-notification-sender` Docker container:
`> start-app.sh`


![Setting-up-second-service-and-kafka](https://github.com/vikrantdeshpande09876/Weapons-Detector-WUPHF/tree/main/Documentation/Screenshots/Setting-up-second-service-and-kafka.gif)

<br><br>
### At the end you should have 3 command-line windows open indicating the Docker-containers are up successfully.

<br><br>
### Exploring the website

1. Navigate to `localhost:5009` and start experimenting!

![Navigation-and-exploring](https://github.com/vikrantdeshpande09876/Weapons-Detector-WUPHF/tree/main/Documentation/Screenshots/Navigation-and-exploring.gif)