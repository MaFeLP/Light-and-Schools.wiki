# Turtle
## Functions:
Main File ([main.py](./../main.py)):
```
def turtle_projects():
    import turtle
    from old_projects import draw_spiral, draw_n_eck
    from important_functions import move_top_left
    from drop_simulation import random_walk

    hugo = turtle.Turtle()
    hugo.shape(shape)
    hugo.speed(speed)

    draw_n_eck(hugo)
    move_top_left(hugo)
    draw_spiral(hugo)

    random_walk(hugo)

    hugo.goto(0.00, 0.00)
    hugo.clear()
```

The turtle uses standard values defined in [the settings file](./settings.py).