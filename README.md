# CST8915 Lab 8: : Deploying and Managing the Algonquin Pet Store (On Steroids)

**Student Name**: Bosi Chen\
**Student ID**: 041040774\
**Course**: CST8915 Full-stack Cloud-native Development\
**Semester**: Winter 2026

---

## Demo Video

🎥 [Watch Demo Video](https://youtu.be/UCQdDZEFGCk)

---

## Task 2

### MongoDB High Availability & Persistence

Set the replicas to 3 and add a volumeClaimTemplates section.

This ensures each pod receives its own dedicated PersistentVolumeClaim (PVC), mapped to an Azure Managed Disk. These disks will stay even if the pods are deleted.

Set the Service to clusterIP: None (Headless), 

This enables a stable network identities (mongodb-0.mongodb), which allows the MongoDB instances to find each other and form a Replica Set.

### RabbitMQ Persistence

Updated the RabbitMQ StatefulSet to mount a persistent volume at /var/lib/rabbitmq.

A subPath mount for the enabled_plugins ConfigMap is used to ensure that the custom configurations remain active while the main data directory is handled by the PVC.

This setup ensures that message queues and definitions are stored on physical disk rather than ephemeral container memory.

### Azure Managed Alternatives

- Azure Cosmos DB: 
  - It is a fully managed NoSQL database that eliminates the needs for manual PVC management and offers high availability.

- Azure Service Bus: 
  - It is a message broker that handles scaling and security without managing Kubernetes nodes.