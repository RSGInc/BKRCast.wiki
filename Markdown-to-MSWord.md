This section provides instructions on how to convert a wiki markdown (\*.md) file to a microsoft word document (\*.docx). 

## Install pandoc

* Download pandoc (version 1.19 or higher) from https://github.com/jgm/pandoc/releases/tag/1.19.1 and install on your machine.
* To verify installation, open a command prompt and type: `pandoc --version` 
* You should see a message telling you the pandoc version installed on your machine

## Convert to DOCX
* Open a command prompt and navigate to your working directory
* Type: `pandoc README.cmd -o README.docx`
* This will create a 'README.docx' file in your working directory
