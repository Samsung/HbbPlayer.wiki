Many smart remote controllers are equipped with Play/Pause button - pressing toggles action play and pause.

![Samsung 2016 smart remote controller](https://github.com/Samsung/HbbPlayer/blob/master/samsung2016remote.jpg)


Action was already implemented and used with UI Play/Pause while pressing "Enter" key when Pause UI element or Play UI element has focus. 

![player UI](https://github.com/Samsung/HbbPlayer/raw/master/screenshot1.jpg)

[Commit](https://github.com/Samsung/HbbPlayer/commit/41bd6f69ad402829a6e9a643c14f532b4e69dd19) joins this action with remote controller keyPress event.

While writing your own application remember to add support for Play/Pause button, not only for separated buttons Play and Pause.