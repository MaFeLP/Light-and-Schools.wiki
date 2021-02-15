# Schräger Wurf (eng.: "sloping throw")
## Main-File ([main.py](./../main.py)):

To plot something using my framework, use the folling function in [main.py](./../main.py).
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
The [plot_template()](./../schraeger_wurf.py#L34) function works without arguments. It uses standard argumments which can be defined in [the settings file](./../settings.py).
