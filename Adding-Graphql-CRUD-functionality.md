Spring and java-graphql implicitly wire up compatible graphql resolvers and schema.

The following pull request shows an example of how to create and "wire" basic CRUD for a new graphql entity that is stored in a database: KafkaConnect:
https://github.com/codingblocks/grafka/pull/27/files

## How it works:
[*schema.graphqls*](https://github.com/codingblocks/grafka/pull/27/files#diff-12906eb9d081428208694446d0489228) contains the graphql schema that defines what functionality is available to the client.

The definition for the "KafkaConnect" entity maps to the [KafkaConnect.kt](https://github.com/codingblocks/grafka/pull/27/files#diff-c62492000d57ce6c42b20afcf51310fe) file in Kotlin. It is currently a stand-alone object, so we need to a new Query definition to let clients query.

The definitions in the Query and Mutation types map to the [KafkaConnectResolver](https://github.com/codingblocks/grafka/pull/27/files#diff-141aff17e89d8251bc1ffc812d71e083). The function names and arguments are wired implicitly, so they must exactly match the definition in *schema.graphqls*. There is probably some way to explicitly associate via annotations too. Note that KafkaConnectResolver implements GraphQLQueryResolver and GraphQLMutationResolver, it doesn't implement any behavior but these implementations are required for the wiring.

The [persistence layer](https://github.com/codingblocks/grafka/pull/27/files#diff-01e620fa832b2cbcd7c3e94de4a0a246) is standard Spring fare, utilizing the annotations in the [KafkaConnectConfig.kt](https://github.com/codingblocks/grafka/pull/27/files#diff-f29b9a5889ce3bf719c211649280b9cb) class. Tables are automatically created by default, as configured in the application properties.

## Sample Queries
Create a new Connect object, and return the new object with it's generated id:
```graphql
mutation {
  newConnect(name: "Test Name", config: "Test Config") {
    connectId
    name
    config
  }
}
```

Get all Connect objects, this method should probably be named "connects"...but it's not:
```graphql
{
  connect {
    connectId
    name
    config
  }
}
```

You can filter by id as well:
```graphql
{
  connect(connectId: "your-id-here") {
    name
  }
}
```

Update a connect instance:
```graphql
mutation {
  updateConnect(connectId:"your-id-here", name: "Test Name", config: "Test Config") {
    connectId
    name
    config
  }
}
```

Finally, you can delete a connect instance:
```graphql
mutation {
  deleteConnect(connectId:"your-id-here")
}
```

TODO: Add link to wiki showing how to relate entities...once it's written!

## About Kafka Connect
[Connect](https://docs.confluent.io/current/connect/index.html) is a framework built-on top of Kafka that provides basic input and output functionality. This pull request adds support for adding the necessary configurations for (eventual) integration.

There are numerous available configurations, so the plan is just to passthrough any text that the user passes to the environment.

Read more about the Kafka architecture as it relates to grafka in the wiki: https://github.com/codingblocks/grafka/wiki/Terminology