## Configure Database

- Update Connection Strings:

| Project  | Configuration File | Configuration Key |
| -------- | ------------------ | ----------------- |
| ClassifiedAds.Migrator | [appsettings.json](/phongnguyend/Practical.CleanArchitecture/blob/master/src/ClassifiedAds.Projects/ClassifiedAds.Migrator/appsettings.json) | ConnectionStrings:ClassifiedAds |
| ClassifiedAds.BackgroundServices | [appsettings.json](/phongnguyend/Practical.CleanArchitecture/blob/master/src/ClassifiedAds.Projects/ClassifiedAds.BackgroundServices/appsettings.json) | ConnectionStrings:ClassifiedAds |
| ClassifiedAds.GRPC | [appsettings.json](/phongnguyend/Practical.CleanArchitecture/blob/master/src/ClassifiedAds.Projects/ClassifiedAds.GRPC/appsettings.json) | ConnectionStrings:ClassifiedAds |
| ClassifiedAds.IdentityServer | [appsettings.json](/phongnguyend/Practical.CleanArchitecture/blob/master/src/ClassifiedAds.Projects/ClassifiedAds.IdentityServer/appsettings.json) | ConnectionStrings:ClassifiedAds |
| ClassifiedAds.NotificationServer | [appsettings.json](/phongnguyend/Practical.CleanArchitecture/blob/master/src/ClassifiedAds.Projects/ClassifiedAds.NotificationServer/appsettings.json) | |
| ClassifiedAds.WebAPI | [appsettings.json](/phongnguyend/Practical.CleanArchitecture/blob/master/src/ClassifiedAds.Projects/ClassifiedAds.WebAPI/appsettings.json) | ConnectionStrings:ClassifiedAds |
| ClassifiedAds.WebMVC | [appsettings.json](/phongnguyend/Practical.CleanArchitecture/blob/master/src/ClassifiedAds.Projects/ClassifiedAds.WebMVC/appsettings.json) | ConnectionStrings:ClassifiedAds |
| ClassifiedAds.GraphQL | [appsettings.json](/phongnguyend/Practical.CleanArchitecture/blob/master/src/ClassifiedAds.Projects/ClassifiedAds.GraphQL/appsettings.json) | ConnectionStrings:ClassifiedAds |
| ClassifiedAds.Ocelot | [appsettings.json](/phongnguyend/Practical.CleanArchitecture/blob/master/src/ClassifiedAds.Projects/ClassifiedAds.Ocelot/appsettings.json) |  |

- Install **dotnet-ef** cli:
```
dotnet tool install --global dotnet-ef --version="3.1"
```
- Navigate to [ClassifiedAds.Migrator](/phongnguyend/Practical.CleanArchitecture/blob/master/src/ClassifiedAds.Projects/ClassifiedAds.Migrator/) and run these commands:
```
dotnet ef migrations add Init --context AdsDbContext
dotnet ef database update --context AdsDbContext
dotnet ef database update --context ConfigurationDbContext
dotnet ef database update --context PersistedGrantDbContext
```

## Configure File Storage

- Open [ClassifiedAds.WebMVC/appsettings.json](/phongnguyend/Practical.CleanArchitecture/blob/master/src/ClassifiedAds.Projects/ClassifiedAds.WebMVC/appsettings.json) and jump to **Storage** section.
```js
"Storage": {
  "Provider": "Local",
},
```

- Use Local Files:
```js
"Storage": {
  "Provider": "Local",
  "Local": {
    "Path": "E:\\files"
  },
},
```

- Use Azure Blob:
```js
"Storage": {
  "Provider": "Azure",
  "Azure": {
    "ConnectionString": "xxx",
    "Container": "classifiedadds"
  },
},
```

- Use Amazon S3:
```js
"Storage": {
  "Provider": "Amazon",
  "Amazon": {
    "AccessKeyID": "xxx",
    "SecretAccessKey": "xxx",
    "BucketName": "classifiedadds",
    "RegionEndpoint": "ap-southeast-1"
  }
},
```

## Configure Message Broker

- Open [ClassifiedAds.WebMVC/appsettings.json](/phongnguyend/Practical.CleanArchitecture/blob/master/src/ClassifiedAds.Projects/ClassifiedAds.WebMVC/appsettings.json) and jump to **MessageBroker** section.
```js
"MessageBroker": {
  "Provider": "RabbitMQ",
}
```

- Use RabbitMQ
```js
"MessageBroker": {
  "Provider": "RabbitMQ",
  "RabbitMQ": {
    "HostName": "localhost",
    "UserName": "guest",
    "Password": "guest",
    "ExchangeName": "amq.direct",
    "RoutingKey_FileUploaded": "classifiedadds_fileuploaded",
    "RoutingKey_FileDeleted": "classifiedadds_filedeleted"
  },
}
```

- Use Kafka:
```js
"MessageBroker": {
  "Provider": "Kafka",
  "Kafka": {
    "BootstrapServers": "localhost:9092",
    "Topic_FileUploaded": "classifiedadds_fileuploaded",
    "Topic_FileDeleted": "classifiedadds_filedeleted"
  },
}
```

- Use Azure Queue Storage:
```js
"MessageBroker": {
  "Provider": "AzureQueue",
  "AzureQueue": {
    "ConnectionString": "xxx",
    "QueueName_FileUploaded": "classifiedadds-fileuploaded",
    "QueueName_FileDeleted": "classifiedadds-filedeleted"
  },
}
```

- Use Azure Service Bus:
```js
"MessageBroker": {
  "Provider": "AzureServiceBus",
  "AzureServiceBus": {
    "ConnectionString": "xxx",
    "QueueName_FileUploaded": "classifiedadds_fileuploaded",
    "QueueName_FileDeleted": "classifiedadds_filedeleted"
  }
}
```