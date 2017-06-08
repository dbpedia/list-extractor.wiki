
##### This page contains the weekly progress reports for my GSoC-2017 project on List-Extractor

## Abstract:

This project aims to augment upon the already existing list-extractor project, which was created by Federica in GSoC 2016. The project focuses on the extraction of relevant but hidden data which lies inside lists in Wikipedia pages. Wikipedia, being the world’s largest encyclopedia, has humongous amount of information present in form of text. While key facts and figures are encapsulated in the resource’s infobox, and some detailed statistics are present in the form of tables, but there’s also a lot of data present in form of lists which are quite unstructured and hence its difficult to form into a semantic relationship. The main objective of the project would be to create a tool that can extract information from wikipedia lists and form appropriate RDF triplets that can be inserted in the DBpedia dataset.

The related blog posts to my project can be found [here](http://techyrazzi.blogspot.in//search/label/GSoC).

## Progress Record

#### Community Bonding:


##### 8th- 16th May:
Going over the existing code again to grasp the finer details of the existing extractor to understand the complete working.

##### 17th - 24th May:
Currently exploring the possible new domains that can be added to the list-extractor. 

Potential Domains to be added(tentative):

* Musical Artists
* Musical Bands
* Educational Institutes
* Written Work(Magazines, Newspapers  etc.)

##### 24th - 27th May:
Analysed the usage of JSONpedia Live service in the existing code in order to use the library programmatically instead of using the live service. Wrote a sample Java code that uses the JSONpedia library and emulates the result of the existing extractor code. Full integration to be done in later weeks.

#### Coding Period:


##### Week 1 (30th May - 4th Jun):

Made slight tweaks with the existing code. Added a new method to clean some of the junk values that were observed during extraction. Also added a method that stores the statistical results of all the extractions that would take place in a csv for evaluation. Added musical domain to the existing code, which was already part of my GSoC warmup task. As discussed with mentors, I'm currently looking at ways to make the list-extractor more scalable. I'll also  look for potential problems in the existing code and improve it wherever required.

##### Week 2 (5th - 11th Jun):

* [5 Jun]: Added support for German language in all the 3 existing domains(Actor, Writer, MusicalArtist). 
* [6-7 Jun]: After that I analysed the wiki-articles and their JSON representations from various domains, in order to figure out if there is some common template that can be exploited to make a more effective and scalable extractor. After analysing many articles from different domains, I realised that while there are several domains that have intersecting sections, a generalized template for the same is not possible. So, I have changed my approach a bit.
* [8-10 Jun]: From now, I'll be focusing on writing the mapping functions that can extract list elements from a given section. Later, domains can be added in the mapping_rules.py inluding the various sections that might exist in the domain articles.
* Made a Major change in the selection of mapper functions. It is now possible to add multiple mappers to a domain, effectively increasing the number of extracted elements, hence increasing accuracy.


## Changes Summary:

* Improved Extraction
* Evaluation method added
* MusicalArtist domain added
* German support added
* Changed select_mapping() to support handling multiple sections

## Mentors:
* Marco Fossati
* Emanuele Storti




