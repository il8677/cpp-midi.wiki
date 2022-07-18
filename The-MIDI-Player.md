cpp-midi contains the `MIDIPlayer` class to play midi files in realtime. Users can attach event callbacks to certain enums, allowing easy control of behaviour:

```cpp
midi::MIDIPlayer player(midiobj);

player.registerEventCallback(midi::NOTE_ON, [](midi::event e){
    std::cout << (unsigned)e.getData().note.note << std::endl;
}); // Prints every time a note gets turned on

player.play();
```

The `play()` function will enter into a loop while the midi file is not done, and will go through the events in real time until the midi file is played.

The signature of the callback function is `std::function<void(Event)>>>`