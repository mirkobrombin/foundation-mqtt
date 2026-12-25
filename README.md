# mqtt

A client for MQTT 5 and MQTT 3.1.1 for Foundation programs. It needs no other library than OpenSSL for TLS.

- `At`, `SecureAt` and `FromAddress` make the settings: name and password, a will, how long the server keeps the session, and
  `IsOld` for MQTT 3.1.1.
- `Open` connects. The client has a `Handle` to ask things and `Events` to read what comes.
- `Publish` sends a message in one of three qualities. It is done when the server has the message.
- `Subscribe` takes a filter with the wildcards `+` and `#`, `Unsubscribe` ends it.
- `NewMessage` makes a message. In MQTT 5 it can carry the type of its contents, a topic for answers, an end of its time, and
  names and values.
- `Fits` tells whether a topic belongs to a filter, to share messages among several tasks.

A lost connection comes back by itself, and so do the subscriptions. `Events` tells both, and whether the server has kept the
session. Messages that had no answer yet are sent again. While there is no connection, `Publish` waits.

When nobody takes the events, the client stops reading, and the server has to wait. It still tells the server that it is there. A
message is confirmed as soon as it is among the `Events`, and not when the program is done with it.

When another client with the same name takes the session, this one ends, so that they do not take it from each other for ever.

## Use

```
dependency mqtt ^0.1.0 registry foundation
dependency octets ^0.1.2 registry foundation
```

```foundation
import mqtt
import octets

fn main() i32 {
    var config = mqtt.At("localhost")
    config.Client = "kitchen"
    const opening = mqtt.Open(config)
    const client = $opening.wait() else reason {
        print(mqtt.Reason(reason))
        return 1
    }
    const mqtt.Client { Handle Events Running } = client
    const subscribing = Handle.Subscribe("house/+/light", .AtLeastOnce)
    match $subscribing.wait() {
        Ok: {}
        Err(reason): {
            print(mqtt.Reason(reason))
            return 1
        }
    }
    const reading = spawn read($Events)
    const word = octets.FromText("on")
    const sending = Handle.Publish(
        mqtt.NewMessage("house/kitchen/light", word)
    )
    match $sending.wait() {
        Ok: {}
        Err(reason): print(mqtt.Reason(reason))
    }
    $reading.wait()
    0
}

// Prints the first message.
task read($events Receiver<mqtt.Event>) void {
    while true {
        const received = events.receive()
        const event = received else {
            return
        }
        match event {
            Arrived(message): {
                print(message.Topic)
                return
            }
            Lost(reason): print(reason)
            _: {}
        }
    }
}
```

The tests follow scripts with the bytes of such a server. The client was also run against Mosquitto 2.0 with both versions, with
and without TLS.

## License

MIT OR Apache-2.0.
