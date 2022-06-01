## Introduction
We use student ID numbers for Koha library numbers and needed to change some of the default field text on the self-registration form for Koha and wrote a bit of JS to do it.

## TL;DR

Our default self-registration form looked like this:
![Screenshot showing the self-registration page for our Koha instance](https://github.com/BI-Library/BI-Library/blob/main/images/bi-koha-self-registration-form.png?raw=true)

Because we require our students to use their student ID number as their library card number, we wanted to clarify the language. Moreover, we wanted to add some additional clarification for our faculty and staff since they do not have student id numbers, and since we are in Europe and few people know what a ZIP is, we wanted to remove it.

Luckily this pretty simple with a little bit of JS added to `OPACUserJS` in Koha System Preferences.

##Installation

1. The basic JS that we used looks like this: 

`$("selector:contains('existing text')").text("replacement text");`

2. For the selector we see that the 'Library card number:' label is in a _for_ attribute inside of a nice semantic HTML _label_ tag, or in selector speak: `label[for='borrower_cardnumber']`.

![Screenshot showing the self-registration page for our Koha instance with the inspect element panel open at the bottom](https://github.com/BI-Library/BI-Library/blob/main/images/bi-koha-self-registration-form-inspect-element.png?raw=true)

So far our code looks like:

`$("label[for='borrower_cardnumber']:contains('existing text')").text("replacement text");`


3. Next we simply fill in the text we want to replace and the text we want to replace it with.

`$("label[for='borrower_cardnumber']:contains('Library card number')").text("BI student ID number:");`

4. Search for Global System Preferences `OPACUserJS`.

![Screenshot showing the global system preference search](https://github.com/BI-Library/BI-Library/blob/main/images/koha-global-system-preferences.png?raw=true)

5. Finally we took the code and dropped it in.

![Screenshot showing the OPACUserJS system preference panel](https://github.com/BI-Library/BI-Library/blob/main/images/koha-OPACUserJS.png?raw=true)

6. The final two edits were performed in the same way.

`$("label[for='borrower_zipcode']:contains('ZIP')").text("Postal code:");`

`$("#memberentry_library > ol > li:nth-child(1) > div.hint:contains('Card number must be between 1 and 32 characters.')").text("BI faculty members and staff should use their date of birth in the format 'ddmmyyyy'");`

### Final result

![Screenshot showing the new self-registration page for our Koha instance](https://github.com/BI-Library/BI-Library/blob/main/images/new-bi-koha-self-registration-form.png?raw=true)