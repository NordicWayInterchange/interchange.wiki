All queues in qpid are persistent. 

Inside the qpid container, the messages are stored in `/work/_your_vhost_name_/messages` that is mounted as a volume in `docker-compose.yaml` to the directory `qpid/messages` on the host.

If the `qpid/messages` directory is left undisturbed, the qpid container will start with the same messages as it had when it was stopped. This is also the case even if the image is removed and rebuilt.

Persistent queues are defined in `config.json` (same file as the v-host name.

```json
   {
      "id": "502bde7b-a4e9-47cb-912d-d960647746b9",
      "name": "onramp",
      "type": "standard",
      "durable": true,
      "holdOnPublishEnabled": false,
      "messageDurability": "ALWAYS",
      "owner": null,
      "lastUpdatedBy": "interchange",
      "createdBy": "interchange"
    }
```

Here, the user in `"lastUpdatedBy": "interchange"` refers to a qpid user and not the interchange app. 

