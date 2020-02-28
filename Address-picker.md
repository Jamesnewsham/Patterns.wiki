## **Contents**

[– User needs](#user-needs)<br>
[– How it works](#how-it-works)<br>
[– Services where this pattern is used](#services-where-this-pattern-is-used-and-link-to-test-example)<br>
[– Status](#status)<br>
[– Error messages](#error-messages)<br>
[– Accessibility statement](#accessibility-statement)<br>
[– Code examples](#code-exampleslinks-to-gds)<br>
[– Research into this pattern](#research-into-this-pattern)<br>
[– Link to next related pattern](#link-to-next-related-pattern)<br>
[– Date of creation + review date](#date-of-creation--review-date)<br>
[– Discuss this pattern](#discuss-this-pattern)<br>

<hr>



## User needs
Help users provide an address using one of the following:

* Address lookup
* Multiple text inputs
* Textarea

<br>


## How it works
We outlined two user flows that depend on whether the form is specifically for a Stockport resident-only journey or if the form is open to a broader audience outside the borough.

For Stockport resident only forms, we now have added some IAG: "You must live in Stockport". ​

If the user types in a Stockport postcode, the system would find their address as normally. ​

For users with new builds they would still have a valid Stockport postcode but their house number may take time to enter the system, so we have put the ability to input their address manually. ​

<a href="https://raw.githubusercontent.com/Jamesnewsham/Patterns/master/Images/FireShot%20Capture%20213%20-%20Digital%20by%20Design%20-%20Address%20picker%20-%20Non%20Stockport%20resident%20-%20journey_%20-%20stockportcouncil.sharepoint.com.png" title="View larger image">

<img src="https://raw.githubusercontent.com/Jamesnewsham/Patterns/master/Images/FireShot%20Capture%20213%20-%20Digital%20by%20Design%20-%20Address%20picker%20-%20Non%20Stockport%20resident%20-%20journey_%20-%20stockportcouncil.sharepoint.com.png" alt="Check eligibility, before you apply user flow"></a>


<a href="https://raw.githubusercontent.com/Jamesnewsham/Patterns/master/Images/FireShot%20Capture%20214%20-%20Digital%20by%20Design%20-%20Address%20picker%20-%20Non%20Stockport%20resident%20-%20journey_%20-%20stockportcouncil.sharepoint.com.png" title="View larger image">

<img src="https://raw.githubusercontent.com/Jamesnewsham/Patterns/master/Images/FireShot%20Capture%20214%20-%20Digital%20by%20Design%20-%20Address%20picker%20-%20Non%20Stockport%20resident%20-%20journey_%20-%20stockportcouncil.sharepoint.com.png" alt="Check eligibility, before you apply user flow"></a>

<br>

An address lookup lets users specify a UK address by entering their postcode and selecting their address from a list. There is also an option to enter a street name or number.

When using an address lookup, you should:

* make it clear that it will only work for UK addresses
* provide a manual option for people with international addresses or addresses that are missing or not properly listed in the address lookup
* let people enter their postcodes in upper or lower case and with or without spaces



**Allow different postcode formats**

It is easier for users if you accept and ignore unwanted characters. This is better than rejecting the input and telling a user they’ve not provided a valid postcode.

You should allow postcodes that contain upper and lower case letters, no spaces, additional spaces at the beginning, middle or end and punctuation like hyphens, brackets, dashes and full stops.

<br>

## Services where this pattern is used and link to test example.

Please click the link to explore what serice this pattern is used in:
[Link-to-master-file]().

<br>

## Status

We are 75% complete.

* Further research is needed into understanding what Verint needs and how it handles the data such as adding a new input of house numbers/ entering other people's data.​
* Set rules for the pattern.​

<br>

## Error messages

Error messages should be styled like this:

<img src="https://user-images.githubusercontent.com/37778927/74935423-21055a00-53e0-11ea-8a5f-a30afdeb05e1.png"/>

<br>

## Accessibility statement

This pattern has a rating of: AA

Accessibility testing is the process of testing the pattern for ease of use with certain disabilities.
[Please see our accessibility guidelines.](https://www.stockport.gov.uk/accessibility-statement)


### Improvements

To make it AAA we need to add voice search.

<br>

## Code examples/links to GDS

 ``` js
<fieldset class="govuk-fieldset">
  <legend class="govuk-fieldset__legend govuk-fieldset__legend--xl">
    <h1 class="govuk-fieldset__heading">
      What is your address?
    </h1>
  </legend>

  <div class="govuk-form-group">
    <label class="govuk-label" for="address-line-1">
      Building and street <span class="govuk-visually-hidden">line 1 of 2</span>
    </label>
    <input class="govuk-input" id="address-line-1" name="address-line-1" type="text" autocomplete="address-line1">
  </div>

  <div class="govuk-form-group">
    <label class="govuk-label" for="address-line-2">
      <span class="govuk-visually-hidden">Building and street line 2 of 2</span>
    </label>
    <input class="govuk-input" id="address-line-2" name="address-line-2" type="text" autocomplete="address-line2">
  </div>

  <div class="govuk-form-group">
    <label class="govuk-label" for="address-town">
      Town or city
    </label>
    <input class="govuk-input govuk-!-width-two-thirds" id="address-town" name="address-town" type="text" autocomplete="address-level2">
  </div>

  <div class="govuk-form-group">
    <label class="govuk-label" for="address-county">
      County
    </label>
    <input class="govuk-input govuk-!-width-two-thirds" id="address-county" name="address-county" type="text">
  </div>

  <div class="govuk-form-group">
    <label class="govuk-label" for="address-postcode">
      Postcode
    </label>
    <input class="govuk-input govuk-input--width-10" id="address-postcode" name="address-postcode" type="text" autocomplete="postal-code">
  </div>

</fieldset>
 ```

<br>

## Research into this pattern

**Non Stockport resident**
![FireShot Capture 213 - Digital by Design - Address picker - Non Stockport resident - journey_ - stockportcouncil sharepoint com](https://user-images.githubusercontent.com/37778927/74939149-506b9500-53e7-11ea-86c1-e6b215992e26.png)

**Stockport resident**
![FireShot Capture 214 - Digital by Design - Address picker - Non Stockport resident - journey_ - stockportcouncil sharepoint com](https://user-images.githubusercontent.com/37778927/74939151-51042b80-53e7-11ea-9579-5953baf253f5.png)


<br>

## Link to next related pattern

[Pattern 1]()<br>
[Pattern 2]()<br>

<br>

## Date of creation + review date

This pattern was created 20.02.20 and will be review 20.08.20

<br>

## Discuss this pattern



<br>

<a href="https://www.youtube.com/watch?v=UGsYyHU7XKs" target="_blank"><img src="http://img.youtube.com/vi/UGsYyHU7XKs/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="50%" border="10" /></a>


<br>
