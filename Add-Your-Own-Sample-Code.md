# COMING SOON!  Add Your Own Sample Java Code

1. Launch the load-test-in-a-box uber jar and start/stop the SUT at least once from the UI.  This full unpacks the [prepackaged SUT](https://github.com/eostermueller/load-test-in-a-box_sut_sample) to your file system.
1. Add a java class with a no-arg constructor and one or more public methods to $HOME/.load-test-in-a-box/sutApp/src/main/java.  Feel free to create your own folders here in your own package space. load-test-in-a-box will re-instantiated your class every time the load generator makes a call, very much like 
[Spring protocol scope](https://docs.spring.io/spring-framework/docs/current/reference/html/core.html#beans-factory-scopes-prototype)
1. Annotate the code.  
    ![image](https://user-images.githubusercontent.com/175773/224430972-e632a1a7-1dff-477a-afae-2732f140f33b.png)



    
# Integrate Sample Code with load-test-in-a-box Resources

## H2

## Wiremock