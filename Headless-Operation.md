If you're on a headless system (linux or mac), you can launch and configure the workbench like this:

Start the workbench:
```
java -jar <myWorkbench.zip>
```

In a separate terminal, add the following workload key to a file named workload.json:
```
{"useCases":[{"processingUnits":[{"description":{"en_US":"http-response_delay_25ms"},"useCaseName":"02_AlienSystems","selected":false,"methodWrapper":{"parameters":[],"declaringClassName":"com.github.eostermueller.tjp2.alien.BackendHttpRequest","methodName":"getBackendData_delay_25ms"}},{"description":{"en_US":"http-response_delay_10s"},"useCaseName":"02_AlienSystems","selected":true,"methodWrapper":{"parameters":[],"declaringClassName":"com.github.eostermueller.tjp2.alien.BackendHttpRequest","methodName":"getBackendData_delay_10s"}},{"description":{"en_US":"http-response_delay_1s"},"useCaseName":"02_AlienSystems","selected":false,"methodWrapper":{"parameters":[],"declaringClassName":"com.github.eostermueller.tjp2.alien.BackendHttpRequest","methodName":"getBackendData_delay_1s"}},{"description":{"en_US":"http-response_noWait"},"useCaseName":"02_AlienSystems","selected":false,"methodWrapper":{"parameters":[],"declaringClassName":"com.github.eostermueller.tjp2.alien.BackendHttpRequest","methodName":"getBackendData_noWait"}}],"name":"02_AlienSystems"}],"origin":0}
```

Then you can start the SUT, specify the above workload to run, then launch the load generator:
```
wget http://localhost:8675/snail4j/startSut
sleep 60
curl -vX PUT http://localhost:9675/traffic/workload -d @workload.json --header "Content-Type: application/json"
wget http://localhost:8675/snail4j/startLg
```

Here's how to stop the load generator and the SUT:
```
wget http://localhost:8675/snail4j/stopSut
sleep 60
wget http://localhost:8675/snail4j/stopLg
```
