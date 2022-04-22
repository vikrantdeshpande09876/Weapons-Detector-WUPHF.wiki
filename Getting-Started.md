### Firing up the `weapons-detector-yolo` service
<ol>
<li>Ensure you're in the <code>main</code> branch of <code>Weapons-Detector-WUPHF</code>:</li>
<code>> git checkout main</code>

<li>Configure your environment parameters in the current directory as a <code>.env</code> file:</li>

<code>DEBUG=False</code>

<code>SECRET_KEY='vikrantsecretkey'</code>

<code>FLASK_HOST='0.0.0.0'</code>

<code>FLASK_PORT='5009'</code>

<code>KAFKA_SERVER='kafka:9093'</code>

<code>RESPONSE_TOPIC='REPORT_WEAPONS'</code>

<code>GROUP_ID='test-consumer-group'</code>

<li>Start the <code>weapons-detector</code> Dockerized application.</li>
<code>> start-app.sh</code>
</ol>
![Setting-up-first-service](https://github.com/vikrantdeshpande09876/Weapons-Detector-WUPHF/tree/main/Documentation/Screenshots/Setting-up-first-service.gif)

<br><br>

### Firing up `kafka` and `wuphf-notification-sender` service
<ol>
<li>Switch into the Git branch called <code>wuphf-notification-sender</code>:</li>
<code>> git checkout wuphf-notification-sender</code>

<li>Start the <code>kafka</code> Docker container (it already contains <code>zookeeper</code> as a dependency so should run fine):</li>
<code>> /kafka-dockerized/start-kafka.sh</code>

<li>Configure your environment parameters in the current directory as a <code>.env</code> file:</li>

<code>KAFKA_SERVER='kafka:9093'</code>

<code>REQUEST_TOPIC='REPORT_WEAPONS'</code>

<code>GROUP_ID='test-consumer-group'</code>

<code>SENDER_EMAIL='***your_outlook_email_address***'</code>

<code>SENDER_PASSWORD='***your_outlook_email_password***'</code>

<code>RECEIVER_EMAIL='vikdeshp@iu.edu'</code>

<li>Start the <code>wuphf-notification-sender</code> Docker container:</li>
<code>> start-app.sh</code>

</ol>
![Setting-up-second-service-and-kafka](https://github.com/vikrantdeshpande09876/Weapons-Detector-WUPHF/tree/main/Documentation/Screenshots/Setting-up-second-service-and-kafka.gif)

<br><br>
### At the end you should have 3 command-line windows open indicating the Docker-containers are up successfully.

<br><br>
### Exploring the website
<ol>
<li>Navigate to <code>localhost:5009</code> and start experimenting!</li>
</ol>
![Setting-up-second-service-and-kafka](https://github.com/vikrantdeshpande09876/Weapons-Detector-WUPHF/tree/main/Documentation/Screenshots/Setting-up-second-service-and-kafka.gif)