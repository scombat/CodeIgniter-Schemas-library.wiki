![Codeigniter Logo](http://www.vesperia.id/img/logos/ci-logo.png)

**CodeIgniter Schemas Library**

1. What Is CodeIgniter Schemas Library
2. What Is CSL For ?
3. What Problem Does CSL Solve ?


## What is CodeIgniter Schemas Library (CSL)
CSL is a Php library for manipulating structured data. CSL helps you to open a new world on google: When your web pages include structured data markup, Google (and other search engines) can use that data to index your content better, present it more prominently in search results, and surface it in new experiences like voice answers, maps, and Google Now.

### History of CSL
CodeIgniter Schemas Library was created by `scombat` current november 2015 with only some basics features
likes Organisation's logo, Corporate contact informations and social profiles. In the first half ensuing the creation, some friends (developers, devops, marketer etc...), begins to use it in production environment.
A choice should be set. Continuing in the order of standard structured data or answering the friends request...
I choose my friend and CSL has been endow of Rich Snippets.


## What Is CSL For?
CSL is designed to do the following : 
* Improve user's experience with search engine and codeigniter's websites.
* Stop define in "hard" template the source code of structured-data for developers.
* Help developers for manipulating data into a really supported format for Search Engines.
* Ensure developers to set valid datas without error.
* Reduce development time.


## What Problem Does CSL Solve ?
Web Applications in a big project have dozens of informations which must be used, each of are different and need a custom more or less complex structure's data.

For example, for a webapp that sold 100 products per categories, with 30 categories,
each category have a single list page like products and each product have a sku (sold keeping unit).
So for enrich UX with seller informations, office information, contact informations and product informations you will need : 

> 1 Home page (Seller informations, office informations)
> 1 Contact (Contact informations)
> 1 * 30 (Categories)
> 30 * 100 (Product page)
> 3032 Structured data (generally made by hands)



