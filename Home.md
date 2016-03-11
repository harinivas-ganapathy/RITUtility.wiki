# Welcome to the RITUtility wiki!


## Purpose:
This repository hosts small utility projects that can be used to simplify tasks involved while testing Web Services applications using Rational Integration Tester.

## UpdateXMLRITTags.html

This is a small utility html file using JavaScript functions that automates adding RIT Tags to Request XMLs. There are instances where the request XML would include hundreds of data fields that pulls data from Test case spreadsheet. RIT TestCase would have tags for these fields. This utility will automatically add the tags to the corresponding element nodes in the Request XML. There is one requirement for this utility to be meaningful. The RIT Tags should have names prefixed with the element-node.

## Example 1:

Consider the below Request XML - 

`<books>
  <book>
    <title></title>
    <author></author>
    <year></year>
    <price></price>
  </book>
</books>`

‘title’, ‘author’, ‘year’ & ‘price’ are the data elements that takes data from the test case sheet.


Below is the sample test case sheet with data columns corresponding to elements in
<title></title>
<price></price>
<author></author>
<year></year> above xml.


![Spreadsheet with Data](https://raw.githubusercontent.com/harinivas-ganapathy/RITUtility/master/images/TestWithData.tiff)


For above Request XML and test case data sheet we would need an XML that is tagged using RIT Tags as below - 

`<books>
  <book>
    <title>%%title%%</title>
    <author>%%author%%</author>
    <year>%%year%%</year>
    <price>%%price%%</price>
  </book>
</books>`

To auto-generate the above XML follow the below steps - 

1. Access the link - https://github.com/harinivas-ganapathy/RITUtility
1. Click on ‘Download Zip’ button to download the RITUtility-master.zip
1. Extract its content.
1. Open UpdateXMLRITTags.html file in the browser.
1. Select the option ‘Plain Name’.
1. Paste the XML into the top text area
1. Click on ‘Process XML’ button below the top text area.
1. The XML tagged with RIT tags would added to second text area in the bottom
1. Copy, paste in RIT Send Request steps.

Refer below figure.

![](https://raw.githubusercontent.com/harinivas-ganapathy/RITUtility/master/images/Example_1.tiff)