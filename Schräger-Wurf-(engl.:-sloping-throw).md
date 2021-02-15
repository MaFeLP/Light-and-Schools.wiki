# Schräger Wurf (eng.: "sloping throw")
## Main-File ([main.py](./../main.py)):

To plot something using my framework, use the folling function in [main.py](./../main.py).
Example-Code:
```
def plotting_projects():
    from schraeger_wurf import get_y, plot_template, multiple_plots
    import matplotlib.pyplot as plot

    # Typ: schraeger_wurf.plot_template
    subplots = [plot_template(velocity=1),
                plot_template(velocity=10),
                plot_template(velocity=25),
                plot_template(velocity=50)]

    multiple_plots(rows=2, columns=2, plot_list=subplots)
    plot.show()
```

## [schraeger_wurf.py](./../../schraeger_wurf.py)
### Formula
![](https://render.githubusercontent.com/render/math?math=$y(x)=y_0+tan(\alpha)\cdot%20x-\frac{g}{2\cdot%20v_0^2\cdot(cos(\alpha))^2}\cdot%20x^2$)
### [plot_template()](./../../schraeger_wurf.py#L34)
The [plot_template()](./../../schraeger_wurf.py#L34) function works without arguments. It uses standard argumments which can be defined in [the settings file](./../../settings.py).

You can, however still use it with arguments:
```
# Create a template which you can plot, if you have split up the results before
def plot_template(x_list=standard_list,                                # list with all x values to plot
                  start_high=standard_start_high,                      # height at which the ball was thrown
                  velocity=standard_v,                                 # velocity with which the ball flies`
                  angle_of_attack=standard_angle_of_attack,            # angle at which the ball was thrown
                  gravitation_constant=standard_gravitation_constant,  # gravitation constant in europe is 9.810
                  symbol="-"):                                         # Symbol which will be used to plot points. "-" draws a line
```

### [get_y()](./../../schraeger_wurf.py#L10)
You can get the y value of given x value by calling this function.
For Information coming soon!

