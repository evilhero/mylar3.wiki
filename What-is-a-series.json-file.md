Metadata rules everything - but when it comes to series info it's harder for that information to get passed to individual issues transparently via the typical comicinfo.xml. 

```series.json``` allows any outside application to use the series metadata already gathered and calculated within Mylar outside of the API.

The ```series.json``` physical file resides in a given series' series directory within Mylar.

## Ok - so why do I need it?
The main benefit in using the series.json file is that it is continually being updated by Mylar when anything series related changes on CV. 

It will take any manually edited data (```description```, ```volume```, ```booktype```, and ```status```) within Mylar over what CV has. 

It will also update items dynamically as required (```total issues```, ```publication run```, ```status```).

Other applications that use it will not have to do any calculations or collating on their side, just to get the same numbers which might not be complete (readers that poll existing metadata don't know that there are 6 issues if you only have 1, if it has ended, the complete years when it was published, etc).

## Red, Yellow - what?
On the series detail page for any given series you will see a series.json tag indicator on the right hand side within the Comic Details tab.

**yellow**: a series.json file is present and detected within the series directory.

**red**: a series.json file is not present within the series directory.

Clicking on the series.json tag when it is either colour, will regenerate/create the series.json file.

The colouring will then become **yellow** to indicate that the file has been generated. 

## How do I create it ?
It can be generated (or updated) in one of 3 ways:
- manually Refreshing the series
- automated db Updater scheduled job running daily (where it checks to see if anything has changed on CV related to the series). 
- on the series detail page by clicking directly on the series.json tag.

## series.json Schema
```
{
 "$id": "https://github.com/mylar3/series_schema.json",
 "$schema": "https://json-schema.org/draft/2020-12/schema",
 "title": "series metadata",
 "type": "object",
 "metadata: {
   "properties": {
     "type": {
       "type": "string",
       "description": "comicSeries"
     },
     "publisher": {
       "type": "string",
       "description": "publisher name"
     },
     "imprint": {
        "type": "string",
        "description": "name of imprint while under publisher"
     },
     "name": {
        "type": "string",
        "description": "title of series"
     },
     "comicid": {
        "type": "string",
        "description": "ComicVine comicid"
     },
     "year": {
        "type": "string",
        "description": "year the series started (publication start)"
     },
     "description_text": {
        "type": "string",
        "description": "description taken from Mylar (un-edited if it comes from CV) with no line breaks, carriage returns, etc"
     },
     "description_formatted": {
        "type": "string",
        "description": "same as above, only contains line breaks, carriage returns, etc."
     },
     "volume": {
        "type": "string",
        "description": volume of the series in relation to other titles (this is in the vX styling, NOT with year - ie. vXXXX)"
     },
     "booktype": {
        "type": "string",
        "description": "booktype of the series (Print, OneShot, TPB or GN)"
     },
     "collects": {
        "type": "object",
        "description": "TPB or GN may collect various single issues/series. This will list them here":
        "properties": {
          "series": {
            "type": "string",
            "description": "title of series"
          },
          "comicid": {
            "type": "string",
            "description": "CV ComicID of series"
          },
          "issueid": {
            "type": "string",
            "description": "CV IssueID of single issue (not valid if multiple issues)"
          },
          "issues": {
            "type": "string",
            "description": "listing of issue numbers present pertaining to related comicid in collection"
          }
        }
     },
     "comicImage": {
        "type": "string",
        "description": "image url link pointing to CV image of series cover (usually issue #1)"
     },
     "total_issues: {
        "type": "string",
        "description": "total issues in the series up until this point in time"
     },
     "publication_run": {
        "type": "string",
        "description": "the start and end of the series in 'Month Year - Month Year' format. If series Status is Continuing, the end value is 'Present'"
     },
     "status": {
        "type": "string",
        "description": "Either 'Continuing' or 'Ended'"
     }
   }
 }
}
```

## Sample series.json 
(all examples are using data from ComicVine)

Example: Print series with Continuing Status
```
{
    "metadata": [{
        "type": "comicSeries",
        "publisher": "DC Comics",
        "imprint": null,
        "name": "Batman/Fortnite: Zero Point",
        "comicid": "135499",
        "year": "2021",
        "description_text": "Six issue crossover mini-series",
        "description_formatted": null,
        "volume": null,
        "booktype": "Print",
        "collects": null,
        "ComicImage": "https://comicvine.gamespot.com/a/uploads/scale_large/6/67663/7921530-01.jpg",
        "total_issues": "1",
        "publication_run": "June 2021 - Present",
        "status": "Continuing"
    }]
}
```
Example: TPB with collects values
```
{
   "metadata":[
      {
         "type":"comicSeries",
         "publisher":"DC Comics",
         "imprint":null,
         "name":"Superman: Zero Hour",
         "comicid":"111701",
         "year":"2018",
         "description_text":"Trade paperback collecting Action Comics #0 & 703, Adventures of Superman #0 & 516, Steel #0 & 8, Superman: Man of Steel #0 & 37 and Superboy #0 & 8",
         "description_formatted":"Trade paperback collecting Action Comics #0 & 703, Adventures of Superman #0 & 516, Steel #0 & 8, Superman: Man of Steel #0 & 37 and Superboy #0 & 8",
         "volume":null,
         "booktype":"TPB",
         "collects":"[{\"series\": \"Action Comics\", \"comicid\": \"4050-18005\", \"issueid\": null, \"issues\": \" #0 & 703\"}, {\"series\": \"Adventures of Superman\", \"comicid\": \"4050-3778\", \"issueid\": null, \"issues\": \" #0 & 516\"}, {\"series\": \"Steel\", \"comicid\": \"4050-5260\", \"issueid\": null, \"issues\": \" #0 & 8\"}, {\"series\": \"Superman: Man of Steel\", \"comicid\": \"4050-4571\", \"issueid\": null, \"issues\": \" #0 & 37\"}, {\"series\": \"Superboy\", \"comicid\": \"4050-5261\", \"issueid\": null, \"issues\": \" #0 & 8\"}]",
         "ComicImage":"https://comicvine1.cbsistatic.com/uploads/scale_large/6/67663/6477329-01.jpg",
         "total_issues":1,
         "publication_run":"June 2018 - June 2018",
         "status":"Ended"
      }
   ]
}
```
Example: Ended status with print booktype and volume present
```
{
   "metadata":[
      {
         "type":"comicSeries",
         "publisher":"DC Comics",
         "imprint":null,
         "name":"Aquaman",
         "comicid":"43022",
         "year":"2011",
         "description_text":"A \"New 52\" initiative title starring Aquaman and Mera as they strive to find a new life on the surface."
         "description_formatted":null,
         "volume":"v5",
         "booktype":"Print",
         "collects":null,
         "ComicImage":"https://comicvine.gamespot.com/a/uploads/scale_large/6/67663/2083416-01.jpg",
         "total_issues":"55",
         "publication_run":"November 2011 - July 2016",
         "status":"Ended"
      }
   ]
}
```