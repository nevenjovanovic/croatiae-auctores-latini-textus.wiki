# Croatiae auctores Latini (CroALa) – exploration and documentation

Notes and explanations for various sub-projects.

# Linguistic analysis of a subset of CroALa texts

Petar Soldo as a [LiLa Erasmus intern](https://lila-erc.eu/#page-top) at the Università Cattolica del Sacro Cuore, CIRCSE, Milan, Italy, Summer semester 2019/2020.

The subset as an XQuery variable:
```xquery

declare variable $docs := ("aa-vv-supetarski.xml", "sisgor-g-prosopopeya.xml", "modr-n-navic.xml", 
"marulus-m-carmina008.xml", "sisgor-g-odae.xml", "bunic-j-de-r.xml", "tubero-comm-rhac.xml", 
"andreis-f-epist-nadasd.xml", "benesa-d_epigr03_croala5095251.croala-lat1.xml", 
"gradic-s-oratio.xml", "boskovic-r-ecl.xml", "kunic-r-hymnus-cererem.xml", "milasin-f-viator.xml");

```

1. Define a subset of CroALa files, copy it to another directory. Create a directory first. Then use the BaseX and XQuery script [create-subset-from-selected-files.xq](https://github.com/nevenjovanovic/croatiae-auctores-latini-textus/blob/master/scripts/xq/create-subset-from-selected-files.xq).
2. Alternatively, clone the `croatiae-auctores-latini-textus` repository, which already contains the subset
2. Create a database from the subset: [createCroALaDBfromsubset.xq](https://github.com/nevenjovanovic/croatiae-auctores-latini-textus/blob/master/scripts/xq/createCroALaDBfromsubset.xq)
3. Create a list of words in the subset: [wordlist-from-subset-db.xq](https://github.com/nevenjovanovic/croatiae-auctores-latini-textus/blob/master/scripts/xq/wordlist-from-subset-db.xq)


