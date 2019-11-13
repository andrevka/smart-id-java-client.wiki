Example of creating a client with configured ssl context on jboss
```java
ResteasyClient client = new ResteasyClientBuilder()
    .sslContext(SmartIdClient.createSslContext(Arrays.asList("pem cert 1", "pem cert 2")))
    .build();

SmartIdClient client = new SmartIdClient();
client.setRelyingPartyUUID("00000000-0000-0000-0000-000000000000");
client.setRelyingPartyName("DEMO");
client.setConfiguredClient(client);
client.setHostUrl("https://sid.demo.sk.ee/smart-id-rp/v1/");
```
Example of creating a client with configured proxy on jboss
```java
ResteasyClient client = new ResteasyClientBuilder()
    .defaultProxy("localhost", 8080, "http")
    .build();

SmartIdClient client = new SmartIdClient();
client.setRelyingPartyUUID("00000000-0000-0000-0000-000000000000");
client.setRelyingPartyName("DEMO");
client.setConfiguredClient(client);
client.setHostUrl("https://sid.demo.sk.ee/smart-id-rp/v1/");
```