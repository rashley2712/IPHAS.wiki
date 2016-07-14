All of the commands issued through the IPHAS tool's interface can be run as a script. The scripting language is very basic at the moment and does not have the concept of variables or loops. It simply runs linearly through a list of commands. The script should be saved as a text file and is invoked when running the IPHAS tool, as the first argument in the command line, eg `iphas script.txt`. Alternatively, a script can be run from within the command-line tool by preceding its name with a `@` character. eg `iphas> @script.txt`.

You can add comments to the script by beginning the line with the `#` character.

An example script, that is more or less the same as the example featured in the [Sample page](https://github.com/rashley2712/IPHAS/wiki/Sample-run) is shown below. 

    echo
    versions
    load r570144-1.fits.fz
    show margins
    show WFFBAND
    draw original
    get cat usno
    plot cat usno
    set maglimit 22
    get cat dr2
    plot cat dr2
    mask dr2
    mask border
    mask usno
    apply
    set spacinglimit 0.5
    make pixels
    get pointings 50 top_pointings
    plot object top_pointings
    draw object top_pointings 1 preview_1