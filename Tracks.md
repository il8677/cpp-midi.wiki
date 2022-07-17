Tracks are stored within `MIDI` objects in `Track` objects. The list of tracks inside a midi object can be retrieved with the `const std::vector<Track>& getTracks()` function:

```cpp
const std::vector<midi::Track>& midiobj.getTracks();
```

Furthermore, a specific track can be taken if the index is known with the `const Track& getTrack(int index)` function:

```cpp
const midi::Track& track1 = midiobj.getTrack(0);
```

_Note that the track numbering starts at 0. Tracks are stored in the same order as the midi file_

The track object itself is just a sequence of [Event](https://github.com/il8677/cpp-midi/wiki/Events) objects.