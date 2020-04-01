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
This pattern enables a user to report an asset that has a physical location using the map component. 

<br>

## How it works

The map helps users to locate and pinpoint an asset by using visual aids. 

### Moving around the map 

Users can manually search the map by several different methods:  

* Click and drag to manoeuvre around the map
* Equally, users can use the keyboard arrows

<br>

### Zooming in on assets 

In order to locate an asset, a user must be able to zoom in on the asset, this can be achieved in several methods depending on the device and the user's preference. 

* Users can zoom in with the button icons on the map 
* By using the mouse wheel
* Using the keyboard plus and minus buttons
* On a mobile device, users can pinch the screen and double-tap

### Address lookup 

Users can search by street address or postcode, doing so will activate the map to zoom in on the search input. Users would then locate the asset that needs to be reported and click on the icon. Clicking an icon will bring up a popup and deepening on the assets state; the action will be different for the user. 

Popup actions: 

* Report the asset 
* View reported asset 

When incorporating the map system for all devices, you must: 

* Make a clear key of the icons 
* Use distinctive shape icons 
* Use different colours 
* Have a border around the boundary of the search area  
* A full-screen view

### Responsive view 

As for the nature of mobiles devices, how to navigate the map would change. For example, the zoom button function would not display and instead, the user would pinch and zoom. 

When incorporating the map system for mobile devices, you must: 

* not have a full-screen icon 
* no zoom buttons 

<br>

## Services where this pattern is used and link to test example.

Please click the link to explore what service this pattern is used in:
[Link-to-master-file]().

<br>

## Status

Working progress

<br>

## Error messages

* Check the postcode and try again 

<br>

## Accessibility statement

This pattern has a rating of AA.

Accessibility testing is the process of testing the pattern for ease of use with specific disabilities.
[Please see our accessibility guidelines.](https://www.stockport.gov.uk/accessibility-statement)


### Improvements

To make it AAA, we need to:

* Add...

<br>

## Code examples/links to GDS

 ``` js
<div class="govuk-form-group govuk-form-group--error">
  <label class="govuk-label" for="address-postcode">
    Postcode
  </label>
  <span id="address-postcode-error" class="govuk-error-message">
    <span class="govuk-visually-hidden">Error:</span> Check the postcode and try again
  </span>
  <input class="govuk-input govuk-input--width-10 govuk-input--error" id="address-postcode" name="address-postcode" type="text" value="Not a postcode" aria-describedby="address-postcode-error" autocomplete="postal-code">
</div>
 ```

<br>

## Research into this pattern

[GOV.UK](https://design-system.service.gov.uk/patterns/addresses/#error-messages)

<br>

## Link to next related pattern

[Pattern 1]()<br>
[Pattern 2]()<br>

<br>

## Date of creation + review date

This pattern was created **.**.** and will be review **.**.**

<br>

## Discuss this pattern


<br>