Sometimes you may want to look at the JSON of a Resource Template that's already in Sinopia, whether for troubleshooting, or to learn how another Resource Template is structured. If you weren't the one who uploaded the Resource Template (or even if you were), you might not have access to the original Resource Template.

But there's a way to "grab" it from Sinopia. Open a terminal window and issue this command:

`curl https://trellis.stage.sinopia.io/repository/ld4p/sinopia:{ID of resource template} -o {name of file to save the JSON to}`

For example:

`curl https://trellis.stage.sinopia.io/repository/ld4p/Sinopia:RT:Demo:SampleResourceFuller -o exported.json`

Notice that you need to use the correct environment in the trellis URL:  `trellis.stage.sinopia.io` or `trellis.sinopia.io` depending on which environment you want to retrieve the resource template from.