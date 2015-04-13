Welcome to the pygame_maker wiki!

# Current goal: Play the ENIGMA tutorial game with the pygame_maker engine
- [x] basic sprites
- [x] basic sounds
- [ ] object types
  - [x] create book-keeping class(es) for events
  - [x] create book-keeping class(es) for actions
  - [x] create book-keeping class(es) for action sequences
  - [ ] manage instances
  - [ ] object instances (interact with event engine, below)
    - [ ] draw sprite
    - [ ] generate collision events
    - [ ] handle minimum set of incoming events
      - collisions with other object instances
      - collisions with room boundaries
      - keyboard/mouse/gamepad input
      - creation
      - destruction
      - execute action sequences
- [ ] basic rooms
- [ ] basic event engine (prioritizes, queues, and transmits events at scheduled times)
- [ ] select and implement embedded scripting language
- [ ] global parameters (those accessed and created in embedded scripts, those referenced in certain action parameters, mouse click xy, etc.)
- [ ] tie pygame maker engine into pygame game loop in pg_template.py
