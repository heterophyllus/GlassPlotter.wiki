
# Starting the Application

## Getting Glass Catalog files
This application utilizes glass catalog files which are freely available. 
The files in the supported formats, Zemax AGF or CODEV XML, should be collected before starting the application.

Zemax AGFs are available from the manufacturers.  CODEV XMLs can be downloaded from [Synopsys support page](https://www.synopsys.com/optical-solutions/support/support-glass-catalog.html).

Some files are included in [this folder](https://github.com/heterophyllus/glassplotter/tree/master/GlassCatalog) for tests.

## Running the Application
Win/Mac executable binaries are available from the [Release page](https://github.com/heterophyllus/glassplotter/releases/latest).
After unzipping the folder, just run "GlassPlotter.exe".

## Loading Glass Catalogs
What to do first is to load glass catalog files.
Go to File->Load AGF or Load XML, and then select all files you need.
We recommend that glass catalog files were stored into the single folder so as to be selected all at once.

After selecting AGF/XML files, the parse result dialog will appear.
If glass data have invalid lines, such properties have NaN value.
