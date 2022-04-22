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
![Setting-up-first-service](https://github.com/vikrantdeshpande09876/Weapons-Detector-WUPHF/tree/main/Documentation/Setting-up-first-service.gif)

