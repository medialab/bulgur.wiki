# Timeline

## What data format can I use ?

Timeline data needs to be represented by `csv` files, tabular text files in which columns are separated by commas.

In this csv files, each row must represent a time object, which can be an event or a timespan.

Here are the basic columns needed to display the timeline (columns names can be mapped in the tool) :

| column name | required | type of value | description |
| ----------- | -------- | ------------- | ----------- |
| name | text | yes | the name of the time object to display in the vis/tooltips |
| category | text | no | the values to use to determine the color and grouping of elements |
| year | number | yes | the year (YYYY) of beginning of the time object|
| month | number | no | the month (1-12) of beginning of the time object|
| day | number | no | the day (1-31) of beginning of the time object|
| time | text | no | the time (hh:mm:ss, e.g. 13:21:31) of beginning of the time object|
| end year | number | no | the year (YYYY) of end of the time object|
| end month | number | no | the month (1-12) of end of the time object|
| end day | number | no | the day (1-31) of end of the time object|
| end time | text | no | the time (hh:mm:ss, e.g. 13:21:31) of end of the time object|

## What tools can I use to build my dataset ?

### [Libre Office](http://fr.libreoffice.org/) 

Build your dataset then click on `file > save as`. Select `csv`as the output format.

### [FramaCalc](https://framacalc.org/)

Start by copy-pasting [this template](https://framacalc.org/quinoa-timeline-template).

### [Google Spreadsheet](https://docs.google.com/spreadsheets/)

Start by copy-pasting [this template](https://docs.google.com/a/sciencespo.fr/spreadsheets/d/15mL1rd-tYnbGbncwGFIjDdrrgJ8CsAjUPOcxVaTE67U/edit?usp=sharing) in your own file.

Then click on `File > download as > csv`.

# Map

# Network
