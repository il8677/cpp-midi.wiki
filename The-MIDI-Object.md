All MIDI files are interacted with the `MIDI` class. Files can be loaded by passing the file path to the constructor:

```cpp
midi::MIDI midiobj("midifile.mid");
```

Alternatively, files can be loaded with the function `MIDI::loadFile(const char* filename)` function:

```cpp
midiobj.loadFile("midifile2.mid");
```

_Note that everything in the library is in the midi namespace._
This will read all data in the midi file into the midi object. The midi data can be further interacted with the [Track](https://github.com/il8677/cpp-midi/wiki/Tracks) and the [Event](https://github.com/il8677/cpp-midi/wiki/Events) objects.