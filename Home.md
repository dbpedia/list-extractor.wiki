# Welcome to the List-Extractor wiki!

## Abstract:
Wikipedia, being the world’s largest encyclopedia, has humongous amount of information present in form of text. While key facts and figures are encapsulated in the resource’s infobox, and some detailed statistics are present in the form of tables, but there’s also a lot of data present in form of lists which are quite unstructured and hence its difficult to form into a semantic relationship. The project focuses on the extraction of relevant but hidden data which lies inside lists in Wikipedia pages. The main objective of the project would be to create a tool that can extract information from wikipedia lists and form appropriate RDF triplets that can be inserted in the DBpedia dataset.

*The inception of this project was in Google Summer of Code 2016, and the it's detailed progress report can be found **[here](https://github.com/dbpedia/extraction-framework/wiki/GSoC_2016_Progress_Federica).***

*The progress report of my contributions can be found **[here](https://github.com/dbpedia/list-extractor/wiki/GSoC-2017:-Krishanu-Konar-progress).***

*The related blog posts to my project can be found **[here](http://techyrazzi.blogspot.in//search/label/GSoC).***

## How to run the tool

`python listExtractor.py [collect_mode] [source] [language]`

* `collect_mode` : `s` or `a`

    * use `s` to specify a single resource or `a` for a class of resources in the next parameter.

* `source`: a string representing a class of resources from DBpedia ontology (right now it works for `Writer`, `Actor` and `MusicalArtist`), or a single Wikipedia page of an actor/writer.

* `language`: `en`, `it`, `de`, `es`

    * a two-letter prefix corresponding to the desired language of Wikipedia pages and SPARQL endpoint to be queried.

## Examples: 

* `python listExtractor.py a Writer it` 
* `python listExtractor.py s William_Gibson en`

If successful, a .ttl file containing RDF statements about the specified source is created inside a subdirectory called `extracted`.

### Requirements
* [Python 2.7](https://www.python.org/download/releases/2.7/) 
* [RDFlib library](http://rdflib.readthedocs.io/en/stable/gettingstarted.html)
* Stable internet connection

