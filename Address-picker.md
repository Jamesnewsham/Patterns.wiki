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
This pattern is to help users provide an address, using one of the following: 

* Address lookup
* Multiple text inputs

<br>


## How it works

The address picker identifies a Stockport address by having users entering their postcode and selecting their address from a list. For occasions where necessary, there is also an option to enter address manually. 


### Address picker 

When using the address picker, you should: 

* Use inset text to inform the user when the address picker is restricted to Stockport addresses only.
* Allow people to enter their postcodes in upper or lower case and with or without spaces.
* Provide a manual option – this should be presented as a link.

<br>

### Manual input

When using the manual input, you should: 

* Make all text inputs mandatory except, Address line 2 which is optional.
* Accommodate for long addresses using larger character allowances. For example, users who might include a flat number or house name.
* Allow people to enter their postcodes in upper or lower case and with or without spaces.

<br>

#### Use the autocomplete attribute on address fields 

Use the autocomplete attribute when asking for a user’s address. This lets browsers autofill the information on a user’s behalf if they’ve entered it previously. 

If you are asking users to enter their address in multiple fields, set the autocomplete attribute on all fields using: 

* For fields labelled ‘Postcode’
* For fields labelled ‘Address Line 1’
* For fields labelled ‘Address Line 2’ 
* For fields labelled ‘Town’

<br>

#### Do not spellcheck user’s addresses 

To make sure the user’s addresses will not be spellchecked, set the spellcheck attribute to false. 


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

This pattern has a rating of: AA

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