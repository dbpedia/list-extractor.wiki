# Welcome to the List-Extractor wiki!

## Abstract:
Wikipedia, being the world’s largest encyclopedia, has humongous amount of information present in form of text. While key facts and figures are encapsulated in the resource’s infobox, and some detailed statistics are present in the form of tables, but there’s also a lot of data present in form of lists which are quite unstructured and hence its difficult to form into a semantic relationship. The project focuses on the extraction of relevant but hidden data which lies inside lists in Wikipedia pages. The main objective of the project would be to create a tool that can extract information from wikipedia lists and form appropriate RDF triplets that can be inserted in the DBpedia dataset.

*The inception of this project was in Google Summer of Code 2016, and the it's detailed progress report can be found **[here](https://github.com/dbpedia/extraction-framework/wiki/GSoC_2016_Progress_Federica).***

*The progress report of my contributions can be found **[here](https://github.com/dbpedia/list-extractor/wiki/GSoC-2017:-Krishanu-Konar-progress).***

*The related blog posts to my project can be found **[here](http://techyrazzi.blogspot.in//search/label/GSoC).***

*Have Questions? Post your queries on the **DBpedia support page [here](https://dbpedia.atlassian.net/wiki/questions)**.*


## Architecture

[[images/List_Extractor_Architecture.jpg]]

The Extractor has 3 main parts:
* **Request Handler**: Selects the resource(s) depending on the user's options and makes corresponding *resource requests* to the JSONpedia service for list data.

* **JSONpedia Service**: JSONpedia Service provides the resource's information in a well-structured *JSON* format, which is used by the mapping functions to form appropriate triples from the list data. Currently, **[JSONpedia Live](http://jsonpedia.org/frontend/index.html)** is being used, which is a web-service and is hence susceptible to be overloaded by large volume of requests. An objective in this year's project is to overcome this bottleneck, and using the **[JSONpedia Library](https://bitbucket.org/hardest/jsonpedia)** instead of the Live service. 

* **Mapper**: This is the set of modules which use the JSON recieved from the JSONpedia Service and produce appropriate triples which can be serialized. The first part is *cleaning* the JSON dictionary to extract only meaningful list data. This data is then passed to a *mapping Selector* module, which using the rules present in the *mapping rules*, which are formed in accordance to the [**DBpedia Ontolgy**](http://downloads.dbpedia.org/current/dbpedia_2015-10.owl), selects the mapping functions that are needed to be applied to the elements. The mapping functions then form appropriate triples, which are then serialized into a RDF graph.


## How to run the tool

`python listExtractor.py [collect_mode] [source] [language]`

* `collect_mode` : `s` or `a`

    * use `s` to specify a single resource or `a` for a class of resources in the next parameter.

* `source`: a string representing a class of resources from DBpedia ontology (right now it works for `Writer`, `Actor` and `MusicalArtist`), or a single Wikipedia page of an actor/writer.

* `language`: `en`, `it`, `de`, `es` (for now, available only for selected domains)

    * a two-letter prefix corresponding to the desired language of Wikipedia pages and SPARQL endpoint to be queried.

* Users can now create their own `mapping_rules` and `mapper_functions` using `rulesGenerator.py`. It is an interactive console based tool that would create `settings.json` and `custom_mappers.json`, which contains user defined mappings and can be used by list extractor!

## Examples: 

* `python listExtractor.py a Writer it` 
* `python listExtractor.py s William_Gibson en`

If successful, a .ttl file containing RDF statements about the specified source is created inside a subdirectory called `extracted`.

### Requirements
* [Python 2.7](https://www.python.org/download/releases/2.7/) 
* [RDFlib library](http://rdflib.readthedocs.io/en/stable/gettingstarted.html)
* Stable internet connection

