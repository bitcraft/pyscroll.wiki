Introduction
============

This wiki page is a work-in-progress.  Anybody is welcome to add to it!


Before You Start
================

Before starting this tutorial, it would be helpful if you had a basic understanding of the python class mechanism and also a basic understanding of how pygame works.  If you already know this stuff, you can skip this links.

https://docs.python.org/2/tutorial/classes.html


Pyscroll and PyTMX
==================

These are two complimentary projects that are designed to take advantage of the excellent Tiled Map Editor.  PyTMX is a python project that will load TMX files and theoretically can be used by any python multimedia library.  At this time PyTMX has built-in support for pygame, but has also been used with pyglet and pysdl2.

Pyscroll uses PyTMX to read TMX map data and then exposes a simple mechanism for pygame.  It just renders maps and provides smooth scrolling.  It doesn't include anything else, by design.


Style
=====

During this tutorial I will closely follow the PEP8 style guidelines.  If you are not familiar with them, you can find digest versions of it online.  If you are using Windows and the IDLE editor, I can strongly suggest that you find a modern IDE and will correctly handle python whitespace.  PyCharm has a no-cost, community edition that will work well.


Getting Started with Pyscroll and PyGame
========================================

Let's get started with a simple game loop.

```python
class QuestGame(object):
    """ This class is a basic game.

    This class will load data, create a pyscroll group, a hero object.
    It also reads input and moves the Hero around the map.
    Finally, it uses a pyscroll group to render the map and Hero.
    """

    def __init__(self):
        """ Init the game here
        """

    def draw(self, surface):
        """ Drawing code goes here
        """

    def handle_input(self):
        """ Handle pygame input events
        """

    def update(self, dt):
        """ Tasks that occur over time should be handled here
        """

    def run(self):
        """ Run the game loop
        """
```

The QuestGame class will be the "main" part of your program.  It will run everything.


Extending QuestGame
===================

If you were to run the program, nothing would happen now.  Add this code so that python will start the program.

```python
# simple wrapper to keep the screen resizeable
def init_screen(width, height):
    global temp_surface
    screen = pygame.display.set_mode((width, height), pygame.RESIZABLE)
    temp_surface = pygame.Surface((width / 2, height / 2)).convert()
    return screen

if __name__ == "__main__":
    pygame.init()
    pygame.font.init()
    screen = init_screen(800, 600)
    pygame.display.set_caption('Quest - An epic journey.')

    try:
        game = QuestGame()
        game.run()
    except:
        pygame.quit()
        raise
```

Setting up the QuestGame
========================

### Input
The input_handling section is going to change a lot during the tutorial.  I am laying out the tutorial by "scaffolding" the structure.  I believe that scaffolding is a great way to learn because you can see why bad solutions are bad and why good solutions are good.

```python
class Hero(pygame.sprite.Sprite):
    """ Our Hero
    """"

class QuestGame(object):
    """ This class is a basic game.

    This class will load data, create a pyscroll group, a hero object.
    It also reads input and moves the Hero around the map.
    Finally, it uses a pyscroll group to render the map and Hero.
    """
    def __init__(self):
        # true while running
        self.running = False

        # load data from pytmx
        tmx_data = pytmx.load_pygame(self.filename)

        # create new data source for pyscroll
        map_data = pyscroll.data.TiledMapData(tmx_data)

        w, h = screen.get_size()

        # create new renderer (camera)
        # clamp_camera is used to prevent the map from scrolling past the edge
        self.map_layer = pyscroll.BufferedRenderer(map_data,
                                                   (w / 2, h / 2),
                                                   clamp_camera=True)

        self.group = PyscrollGroup(map_layer=self.map_layer)
        self.hero = Hero()

        # put the hero in the center of the map
        self.hero.position = self.map_layer.rect.center

        # add our hero to the group
        self.group.add(self.hero)

    def draw(self, surface):
        """ Drawing code goes here
        """
        # center the map/screen on our Hero
        self.group.center(self.hero.rect.center)

        # draw the map and all sprites
        self.group.draw(surface)

    def handle_input(self):
        """ Handle pygame input events
        """
        for event in pygame.event.get():
            if event.type == QUIT:
                self.running = False
                break

            elif event.type == KEYDOWN:
                if event.key == K_ESCAPE:
                    self.running = False
                    break

            # this will be handled if the window is resized
            elif event.type == VIDEORESIZE:
                init_screen(event.w, event.h)
                self.map_layer.set_size((event.w / 2, event.h / 2))

        # using get_pressed is slightly less accurate than testing for events,
        # but is much easier to use.
        pressed = pygame.key.get_pressed()
        if pressed[K_UP]:
            self.hero.position[1] = -HERO_MOVE_SPEED
        elif pressed[K_DOWN]:
            self.hero.position[1] = HERO_MOVE_SPEED

        if pressed[K_LEFT]:
            self.hero.position[0] = -HERO_MOVE_SPEED
        elif pressed[K_RIGHT]:
            self.hero.position[0] = HERO_MOVE_SPEED

    def run(self):
        """ Run the game loop
        """
        clock = pygame.time.Clock()
        fps = 60
        scale = pygame.transform.scale
        self.running = True

        try:
            while self.running:
                dt = clock.tick(fps) / 1000.
                self.handle_input()
                self.update(dt)
                self.draw(temp_surface)
                scale(temp_surface, screen.get_size(), screen)
                pygame.display.flip()

        except KeyboardInterrupt:
            self.running = False
```

Scrolling
=========

If you run the code now, you should be able to watch the hero move around.  But wait, its not scrolling!  Pyscroll has one simple method of scrolling a map.  Just call .center((x, y)) on your pyscroll object and it will move that (x, y) point to the center of your screen.

Pyscroll includes a PyscrollGroup object which you absolutely should use if you want to handle pygame sprites.


Adding Scrolling
================

