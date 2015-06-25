Welcome to the pygame_maker wiki!

# Current goal: Play the ENIGMA tutorial game with the pygame_maker engine
- [x] basic sprites
- [x] basic sounds
- [ ] object types
  - [x] create book-keeping class(es) for events
  - [x] create book-keeping class(es) for actions
  - [x] create book-keeping class(es) for action sequences
  - [x] manage instances
  - [x] object instances (interact with event engine, below)
    - [x] draw sprite
    - [ ] generate collision events
    - [ ] handle minimum set of incoming events
      - [ ] collisions with other object instances
      - [x] collisions with room boundaries
      - [ ] keyboard/mouse/gamepad input
      - [x] creation
      - [x] destruction
      - [x] execute action sequences
- [ ] basic rooms
- [ ] basic event engine (prioritizes, queues, and transmits events at scheduled times)
- [x] select and implement embedded scripting language
- [x] global parameters (those accessed and created in embedded scripts, those referenced in certain action parameters, mouse click xy, etc.)
- [ ] tie pygame maker engine into pygame game loop in pg_template.py
