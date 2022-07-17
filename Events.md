Much like Tracks, Events can be retrieved from Tracks as a vector, or with an index, but also directly from a midi object with both the track and event indicies:

```cpp
const std::vector<midi::Event>& events = track.getEvents();
const midi::Event& event = track.getEvent(0);
const midi::Event& event2 = midiobj.getEvent(0, 0);
```

The event object is the bread and butter of everything midi. It contains all event data as well as the timing of events. General data can be retrieved with the following:

```cpp
midi::event_delta_t tickDelta = event.getTickDelta(); // Retrieves the tick delta between this event, and the last event in the same track
midi::event_delta_t tick = event.getTick(); // Retrieves the tick delta between this event, and the beginning of file
midi::TrackEventType eventType = event.getType(); // Retrieves the enum of what midi event type this is
midi::channel_t channel = event.getChannel(); // Retrieves which channel this event should operate on
```

Event types are stored with the TrackEventType enum.

Specific data provided for specific events are stored as a union. The union can be retrieved with the `getData()` function, with further data stored within the union:

```cpp
midi::Event::EventData data = event.getData();
char note = data.note.note;
```

The main enums unions can be found in the following table:

| Enum          |     Union     |  arg1     |  arg2      |
| ------------- |---------------| ------    | -------    |
| NOTE_OFF      | note          | note      |  velocity  |
| NOTE_ON       | note          |   note    |   velocity |
| POLY          | poly          |    note   |  value     |
| CONTROLLER    | controller    |  function |  value     |
| PROGRAM       | program       | program   |   N/A      |
| CHANNEL_PRESSURE| channelPressure | value | N/A |
| PITCH_BEND_CHANGE | pitchBend | LSB | MSB |
| SET_TEMPO | tempo | msPerBeat | N/A |