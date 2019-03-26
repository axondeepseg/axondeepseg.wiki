# Intro
For the AxonDeepSeg project, we code with Matplotlib object-oriented interface to plot or visualize data. We don't recommend the usage of `pyplot` because it is a convenience module and therefore can add unwanted operation or module loading in the background. Instead, it is encouraged to use the object-oriented (OO) interface as much as possible. Nonetheless, there are some cases where `pyplot` is useful and should be used, for instance in a jupyter notebook where direct visualization is needed, or at the really last step of your program. 

# The OO interface
For the AxonDeepSeg source code, the OO interface is the only plotting api tolerated. It doesn't provide commands such as `plt.show()` or `Figure.show()`, so the way to handle visualization is different and might require some time to get familiar with it. However, there is nothing new and, if not more, the `matplotlib.pyplot` functionalities are available.

## How To Use The OO Interface
To get an idea on how to code OO, here's some useful links:

* **Our way:** Pure OO (no pyplot!): [https://matplotlib.org/gallery/api/agg_oo_sgskip.html](https://matplotlib.org/gallery/api/agg_oo_sgskip.html)
* A link with great examples: [https://python4astronomers.github.io/plotting/advanced.html](https://python4astronomers.github.io/plotting/advanced.html)

Other reading: 
* [Life cycle of a plot](https://matplotlib.org/tutorials/introductory/lifecycle.html): They use `pyplot` a lot, but there are some good examples. 

# AxonDeepSeg Convention
1. Visualization/plotting methods or functions should do only one thing: make the visualization of your data. Evaluate and store data somewhere in a class, a container, or on the drive, then pass it to the visualization function.
2. Plotting functions or methods should return a `matplotlib.figure.Figure` object. Therefore it's up to the caller to handle the display or saving of the figure.
Therefore the typical architecture of a plotting function is:
* Zero or one argument. The argument will be the data you want to plot or the path pointing towards it.
* A meaningful name such as `draw_<name_of_what_is_going_to_be_drawn>`
* A pure set of OO plotting operation (i.e. no pyplot)
* A `return` statement returning a `matplotlib.figure.Figure`

Here's an example for a simple visualization module:

    from matplotlib.backends.backend_agg import FigureCanvasAgg as FigureCanvas
    from matplotlib.figure import Figure
    
    def create_figure_with_four_colormaps(img):
        """
        Return a `matplotlib.figure.Figure` of the input image in four different colorspace.
        """
        fig = Figure(figsize=(12,10))
        FigureCanvas(fig)
        fig.subplots(2,2)
    
        for ax, cmap in zip(fig.axes, ('gray', 'viridis', 'Spectral', 'flag')):
            ax.imshow(img, cmap=cmap)
            ax.set_title("Axon with %s" % cmap)
            ax.grid(True)
            ax.set_xlabel('x')
            ax.set_ylabel('y')
    
        return fig
    
    if __name__ == "__main__":
        import imageio
        # Load an image from the current directory
        img = imageio.imread("./image.png")
        fig = create_axon_figure(img)
        # Save the image in the current directory
        fig.savefig("./tada.png")

Try this example with any images ;-).

**NB:** It is possible not to use `pyplot.show()` in a Jupyter notebook ([link here](https://stackoverflow.com/a/45631792/1076483))