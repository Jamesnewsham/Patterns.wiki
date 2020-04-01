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
This pattern informs the user when they are about to make a payment and to be notified when they have successfully or unsuccessfully made a payment.  

The page notifies the user of: 

* The handover to the third-party payment application.
* The success of payment.
* Failure of payments: payment declined or service error.

<br>


## How it works

The pay pattern provides users with relevant information when handing over to the third-party application. 

### Handover to third party application 

Prior to the payment users will be able to review the amount before being handed over to payment on a third-party application page. Informing the user before payment will build trust and confidence when going to an external payment page. 

#### Handover page must include: 

* The amount that the user is paying.
* Instructions on what is going to happen next.

<br>

### Endpoint payment unsuccessful 

This page is used when there is an unexpected technical error with the service or website. 

#### Endpoint payments unsuccessful due to a technical error, it must include: 

* Inform the user that a problem has accord via a H1.
* Contact information of the service if possible.
* Inform the user that no money has been taken, as body text.
* Go back to try the payment again, as a primary button.
* Go to the homepage, as a link.

##### Do not include 

* Breadcrumbs 
* A – Z

<br>

### Endpoint payment declined  

Use this when a user’s payment process has failed.

#### Endpoint payment declined must include:

* The payment was declined - if known why the payment was declined. 
* Inform the user that no money has been taken, as body text.
* What the user must do next – for example, “Contact your bank”.
* Go back to try the payment again, as a primary button.
* Go to the homepage, as a link.

##### Do not include 

* Breadcrumbs 
* A – Z

<br>

### Success page

Reassure users that they have completed a transaction and helps them understand what to expect next. The content will change depending on the logic of the user through the form. 

#### Confirmation page must include: 

* a reference number, if there is one 
* what happens next 
* go to the homepage, as a link 
* Breadcrumbs 
* A-Z search 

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

This pattern has a rating of AA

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