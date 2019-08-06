Sometimes you may want to look at the JSON of a Resource Template that's already in Sinopia, whether for troubleshooting, or to learn how another Resource Template is structured. If you weren't the one who uploaded the Resource Template (or even if you were), you might not have access to the original Resource Template (or Profile where the Resource Template lives).

From the Resource Templates tab in Sinopia, click the Download link to download the Resource Template as a file.

Note: You're retrieving the JSON for a Resource Template, not a Profile. So you won't be able to open the retrieved JSON file in the Profile Editor unless you [turn it into a Profile](https://github.com/LD4P/sinopia/wiki/How-to-turn-a-Resource-Template-into-an-importable-Profile).



***
Before the Download feature was added to the Sinopia UI, you had to use the command line to download a Resource Template. That method is documented here in case needed:

Open a terminal window and issue this command:

`curl https://trellis.stage.sinopia.io/repository/ld4p/{ID of resource template} -o {name of file to save the JSON to}`

For example:

`curl https://trellis.stage.sinopia.io/repository/ld4p/Sinopia:RT:Demo:SampleResourceFuller -o exported.json`

Notice that you need to use the correct environment in the trellis URL:  `trellis.stage.sinopia.io` or `trellis.sinopia.io` depending on which environment you want to retrieve the resource template from.
