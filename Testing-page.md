<p Previous a href="https://github.com/Jamesnewsham/Patterns/wiki/Address-picker" title="Previous page">

<img align="left" width="50px" src="https://raw.githubusercontent.com/Jamesnewsham/Patterns/master/Images/9.5-512.png" alt="Check eligibility, before you apply user flow"></a>

<a href="https://github.com/Jamesnewsham/Patterns/wiki/Address-picker" title="Next page">

<img align="right" width="50px" src="https://raw.githubusercontent.com/Jamesnewsham/Patterns/master/Images/9.5-512%20(1).png" alt="Check eligibility, before you apply user flow"></a>


<a href="https://raw.githubusercontent.com/Jamesnewsham/Patterns/master/Images/FireShot%20Capture%20213%20-%20Digital%20by%20Design%20-%20Address%20picker%20-%20Non%20Stockport%20resident%20-%20journey_%20-%20stockportcouncil.sharepoint.com.png" title="View larger image">

<img src="https://raw.githubusercontent.com/Jamesnewsham/Patterns/master/Images/FireShot%20Capture%20213%20-%20Digital%20by%20Design%20-%20Address%20picker%20-%20Non%20Stockport%20resident%20-%20journey_%20-%20stockportcouncil.sharepoint.com.png" alt="Check eligibility, before you apply user flow"></a>

<br>
<br>


<a href="https://raw.githubusercontent.com/Jamesnewsham/Patterns/master/Images/FireShot%20Capture%20211%20-%20Axure%20Cloud%20-%20app.axure.cloud.png" title="View larger image">

<img src="https://raw.githubusercontent.com/Jamesnewsham/Patterns/master/Images/FireShot%20Capture%20211%20-%20Axure%20Cloud%20-%20app.axure.cloud.png" alt="Check eligibility, before you apply user flow"></a>


<a href="https://raw.githubusercontent.com/Jamesnewsham/Patterns/master/Images/FireShot%20Capture%20213%20-%20Digital%20by%20Design%20-%20Address%20picker%20-%20Non%20Stockport%20resident%20-%20journey_%20-%20stockportcouncil.sharepoint.com.png" title="View larger image">

<img src="https://raw.githubusercontent.com/Jamesnewsham/Patterns/master/Images/FireShot%20Capture%20213%20-%20Digital%20by%20Design%20-%20Address%20picker%20-%20Non%20Stockport%20resident%20-%20journey_%20-%20stockportcouncil.sharepoint.com.png" alt="Check eligibility, before you apply user flow"></a>

# Page heading
<br>
This component is the main heading of the current page, which lets the user know what information is being asked for or provided.
<br>
<br>

## When to use

<br>
Use a page heading on every page.
<br>
<br>
You can also include a section heading if it helps the user know where they are in a service. For example, in long services and those with more than one section.
<br>
<br>

## How it works
Every page must have a main heading coded as an `<h1>`.
<br>
<br>

![FireShot Capture 177 - HMRC Assets Frontend components and patterns - hmrc github io](https://user-images.githubusercontent.com/37778927/73829537-09807b80-47fb-11ea-951a-64531789d9ac.png)

<h3>

> ```
> <header class="page-heading">
> <h1 class="heading-xlarge">What is your name?</h1>
> </header>
> ```

</h3>

<br>

For accessibility reasons, if you use a section heading, it should be coded as a paragraph `<p>` tag inside a `<header>`.

<br>
<br>

![FireShot Capture 178 - HMRC Assets Frontend components and patterns - hmrc github io](https://user-images.githubusercontent.com/37778927/73829984-ca9ef580-47fb-11ea-8d1e-f44f2c6811a3.png)

<h3>

>  ```
>  <header class="page-heading">
>    <h1 class="heading-xlarge">What is your name?</h1>
>    <p class="heading-secondary"><span class="visuallyhidden">This section is </span>Personal details</p>
> </header>
> ```

</h3>

<br>

This makes sure that when using screen readers and other assistive technologies, the page heading and the section heading are:

* separate
* in the correct source order
* displayed the correct way
* read out the correct way

<br>

Change or remove any visually hidden content to meet your users’ needs.


# Research

The recommended code has been tested with screen reader users and all browsers, devices and assistive technologies. Research showed it:

* displayed as expected
* worked consistently across different assistive technologies
* helped users know where they were in the service
* did not distract users from their task

<br>

We need more research. If you have used the page heading and section heading, get in touch to share your research findings.
