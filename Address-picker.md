## **Contents**

[- When to use it](https://github.com/Jamesnewsham/Patterns/wiki/Book-Research)<br>
[- What it looks like](https://github.com/Jamesnewsham/Patterns/wiki/Book-Research)<br>
[- How it works](https://github.com/Jamesnewsham/Patterns/wiki/Book-Research)<br>
[- Services where this pattern is used](https://github.com/Jamesnewsham/Patterns/wiki/Book-Research)<br>
[- What service patterns it is used in](https://github.com/Jamesnewsham/Patterns/wiki/Book-Research)<br>
[- Status](https://github.com/Jamesnewsham/Patterns/wiki/Book-Research)<br>
[- Error messages]()<br>
[- Accessibility statement](https://github.com/Jamesnewsham/Patterns/wiki/Book-Research)<br>
[- Code examples](https://github.com/Jamesnewsham/Patterns/wiki/Book-Research)<br>
[- Research into this pattern](https://github.com/Jamesnewsham/Patterns/wiki/Book-Research)<br>
[- Link to next related pattern](https://github.com/Jamesnewsham/Patterns/wiki/Book-Research)<br>
[- Date of creation + review date](https://github.com/Jamesnewsham/Patterns/wiki/Book-Research)<br>
[- Discuss this pattern](https://github.com/Jamesnewsham/Patterns/wiki/Book-Research)<br>

<hr>



## When to use it
Help users provide an address using one of the following:

* Address lookup
* Multiple text inputs
* Textarea

<br>

## What it looks like

<br>

<img src="https://user-images.githubusercontent.com/37778927/74920401-091fdd00-53c4-11ea-9da6-6012149d0473.png"/>

<br>
<br>

## How it works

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

This pattern is used in: 
* Book a pest control treatment
* Book a school trip
* Book a specialist debt advice appointment
* Book a taxi driver knowledge test

[Link-to-test]().

<br>

## Status (where we are with the development, next steps for development)

We are 75% complete.

* Further research is needed into understanding what Verint needs and how it handles the data such as adding a new input of house numbers/ entering other people's data.​
* Set rules for the pattern.​

<br>

## Error messages

Error messages should be styled like this:

<img src="https://user-images.githubusercontent.com/37778927/74935423-21055a00-53e0-11ea-8a5f-a30afdeb05e1.png"/>

<br>

## Accessibility statement

Accessibility testing is the process of testing the pattern for ease of use with certain disabilities.
It is done to ensure to that any new component can easily be accessible by physically disabled individuals despite any respective handicaps.

This pattern has a rating of: AA

### Improvements

to make it AAA we need to add voice search. 

<br>

## Code examples/links to GDS

 ```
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

We outlined two user flows that is used depending on weather the form is specifically for a Stockport resident only or not. ​

For Stockport resident only forms, we now have added some IAG stating: "You must live in Stockport" this being a second genital note to for the user. ​

If the user types in a Stockport postcode, the system would find their address as normally. ​

For users with new builds they would still have a valid Stockport postcode but their house number may take time to enter the system, so we have put the ability to input their address manually. ​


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

