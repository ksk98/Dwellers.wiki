## How to ...

### How to launch
Just run [main.exe](dist/main.exe).
It may occur that the executable will be out of date.
In that case the file can be recreated.

### How to create executable
```
venv/Scripts/activate
python setup.py install
python setup.py py2exe
```

### How to compile from console
May require to install jsonpickle (`pip install jsonpickle`)
```
venv/Scripts/activate
py main.py
```

### How to play
  * Create a character and distribute skillpoints
  * Create or join a lobby
  * Press ready and start the game
  * Host leads the party trough the rooms
  * When hostiles will be met in a room, a fight will break
  * Each participant of the fight gets one chance to do something during the round
    * Unless the fight ends before his/her turn
  * Fight continues until one side is defeated
  * Dungeon ends after the last room and the score is displayed
  * The lobby is disbanded
