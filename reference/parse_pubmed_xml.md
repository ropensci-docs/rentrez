# Summarize an XML record from pubmed.

Note: this function assumes all records are of the type "PubmedArticle"
and will return an empty record for any other type (including books).

## Usage

``` r
parse_pubmed_xml(record)
```

## Arguments

- record:

  Either and XMLInternalDocument or character the record to be parsed (
  expected to come from
  [`entrez_fetch`](https://docs.ropensci.org/rentrez/reference/entrez_fetch.md))

## Value

Either a single pubmed_record object, or a list of several

## Examples

``` r
# \donttest{
hox_paper <- entrez_search(db="pubmed", term="10.1038/nature08789[doi]")
hox_rel <- entrez_link(db="pubmed", dbfrom="pubmed", id=hox_paper$ids)
#> Error in curl::curl_fetch_memory(url, handle = handle): Transferred a partial file [eutils.ncbi.nlm.nih.gov]:
#> transfer closed with outstanding read data remaining
recs <- entrez_fetch(db="pubmed", 
                       id=hox_rel$links$pubmed_pubmed[1:3], 
                       rettype="xml")
#> Error: object 'hox_rel' not found
parse_pubmed_xml(recs)
#> Error: object 'recs' not found
# }
```
