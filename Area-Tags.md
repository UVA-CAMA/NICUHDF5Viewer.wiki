I have received a few questions about how the area tags work. Of course, the area could be computed a bunch of different ways - I am not saying this is THE way to compute the area - just that this is the way we did it in the BAP. You can write your own method to do it your way!

### Where in the code are they computed?
The area tags are computed primarily using the [threshtags2.m](https://github.com/UVA-CAMA/NICUHDF5Viewer/blob/master/threshtags2.m) function. 

### A change in the area calculation
With BAP 2.0, I made a mistake in the threshtags2.m algorithm, and the area calculation is slightly off, as described [here](https://github.com/UVA-CAMA/NICUHDF5Viewer/issues/21). In BAP 2.1 going forward, the area will be computed as described below.

### Let's explain via example:
Let's assume we have some sample SpO2% data that looks like this:

    x = [79,78,77,81,82,81,80,81];
    xt = 1:8;

If we plot the data, we get this:

    plot(xt,x)
    hold on
    xlabel('Time')
    ylabel('SpO2%')
    title('How NOT to calculate the area')
    hold off

Now, this graph above shows how we do NOT calculate the area! A better way to look at the data to understand what we compute is like this:

    scatter(xt,x)
    hold on
    xlabel('Time')
    ylabel('SpO2%')
    title('A better way to think about how we calculate the area')
    hold off

Now, we need to draw a few lines on this graph to get a fuller understanding:

