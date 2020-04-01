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
Use this pattern when the service requires a phone number or email address.

<br>

## How it works

If you are asking users for both details, then they should be presented on the same page, if a service is only collecting one of the two, then it be displayed on its own page.

If you are asking users for both details, then they should be presented on the same page, if a service is only collecting one of the two, then it be displayed on its own page.

### Phone number

When collecting a user’s phone number, you should:

* Allow users to enter a phone number in multiple formats. For example, this could be an area code, spaces, hyphens, brackets and dashes, and with +44.
* Validate phone numbers so you can let users know if they have entered one incorrectly. 

#### Use the autocomplete attribute on phone numbers 

Use the autocomplete attribute when asking for a phone number. This lets browsers autofill the information on a user’s behalf if they’ve entered it previously. 

If you are asking users to enter their phone number, set the autocomplete attribute on all fields using: 

for fields labelled ‘phone number’ 

### Email

When asking users for their email address, you must: 

* Validate the email address

#### Use the autocomplete attribute on emails  

Use the autocomplete attribute when asking for an email address This lets browsers autofill the information on a user’s behalf if they’ve entered it previously. 

If you are asking users to enter their email address, set the autocomplete attribute on all fields using: 

for fields labelled ‘email address’ 


#### Do not spellcheck user’s email addresses 

Make sure the user’s email addresses will not be spellchecked, set the spellcheck attribute to false. 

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