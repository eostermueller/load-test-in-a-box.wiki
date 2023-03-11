# Add Your Own Sample Java Code

1. Launch the load-test-in-a-box uber jar.  In the browser GUI at http://localhost:8675,  and start the SUT.  This fully unpacks the [prepackaged SUT](https://github.com/eostermueller/load-test-in-a-box_sut_sample) to your file system.
1. Create a folder for the package for your new class here: $HOME/.load-test-in-a-box/sutApp/src/main/java.  EXAMPLE:  If your package is com.github.goofey, create $HOME/.load-test-in-a-box/sutApp/src/main/java/com/github/goofey. 
1. Add a java class with a no-arg constructor and one or more public methods to the package you created above.  The load-test-in-a-box will re-instantiated your class every time the load generator makes a call, very much like 
[Spring protocol scope](https://docs.spring.io/spring-framework/docs/current/reference/html/core.html#beans-factory-scopes-prototype)
1. Annotate the code as shown here:
    ![image](https://user-images.githubusercontent.com/175773/224467280-075425b3-d2e9-4127-b1f3-07fc9c24743a.png)

1. Edit $HOME/.load-test-in-a-box/load-test-in-a-box.json.  Make sure the following property points to the package of the class you created in the above step.
    ```
      "useCaseSearchCriteria" : "com.github.goofey",
    ```
1. Stop the SUT, restart the uber jar, and start the SUT.  This will compile your new class.  Look in ```$HOME/.load-test-in-a-box/log/sutApp.log``` for compiler success/failure messages.
1. Select "Advanced / @Load Annotations" and select the method you want to run (as shown in the right half of the above screenshot).
1. Start the Load Generator.

    
# Integrate Sample Code with load-test-in-a-box Resources

## H2

1. Implement code [like this](https://github.com/eostermueller/load-test-in-a-box_sut_sample/blob/master/src/main/java/com/github/eostermueller/tjp2/dataaccess_3/AccountMgr3.java#L23-L39) to retrieve a JDBC connection to the H2 database with 3+ million rows of records.
1. Then add code like this to retrieve the JDBC connection:
    '''java.sql.Connection con = this.getPerfSandboxSingleton.getConnection();```


## Wiremock

1. Start with the same "AppContext" code from the above JDBC example.
1. Just like in [this example](https://github.com/eostermueller/load-test-in-a-box_sut_sample/blob/master/src/main/java/com/github/eostermueller/tjp2/alien/BackendHttpRequest.java#L30-L38) use this code to create the URL used to access a wiremock URL to the path ```/noDelay```:
    ```this.getAppContext().getWiremockBaseUrl() + "/noDelay"```
1. Modify the json files here:  ```$HOME/.load-test-in-a-box/wiremock/src/main/resources/mappings``` according to [this Wiremock doc](https://wiremock.org/docs/running-standalone/).  Just look for the section titled ```JSON file configuration```.