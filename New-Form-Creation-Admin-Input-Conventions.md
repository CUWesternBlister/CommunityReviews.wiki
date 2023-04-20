# Creating a new fluent form for blister community reviews.
## "Admin Field Label" conventions
* input the version/wording of the question you want to be displayed above the answer to the question on the review/custom post.
* For the title questions make this input with the following (these will not display on review, but are useful for metadata and formatting the title):
> * Brand Field(s) = "brand"
> * Product Field(s) = "product"
> * Model-Year Field = "model-year"
> * Ski Length or Snowboard Length Field = "length"
> * Ski Boot Size Field = "boot size"
## "Container Class" conventions (under advanced options):
* type (css class): {title, testingConditions, multipleChoice, testimony}
> * text field's "Container Class" = "testimony"
> * multiple choice field's "Container Class" = "multipleChoice"
> * checkbox field's "Container Class" = "testingConditions"
* if title question: title_position# 
> * length question "Container Class" = "title_3" 
> * model-year question "Container Class" = "title_4"
* if the title question is a conditional question: title_position#_conditional
> * for brand title "Container Class": "title_1_conditionalBrand" 
> * for product title "Container Class": "title_2_conditionalProduct"

**The "Container Class" is an admin input to specify custom styling, which is what we are doing by entering the name of our CSS class in this input.**
## "Name Attribute" convention (under advanced options)
This fix requires the following updates to code and fluent forms: 
* if correcting an existing fluent form, then all of the "Name Attribute" inputs of the fluent form fields need to be replaced with the fluent form "Name Attribute" input convention, 
> * Legend/guide for this naming convention: [https://docs.google.com/spreadsheets/d/1ZuUI082WjqrmtPF_E4CzjK4bUR8O4vPnCk2sT5eEePM/edit?usp=sharing](url) 
* If adding a field/question, just let the fluent form auto-generate this field.
> * Best to make corrections, then add fields so that there are no conflicting name_attributes.

**Of each form, the brand dropdown needs to have the "Name Attribute" = "dropdown", and the product dropdown needs the "Name Attribute" = "dropdown_2". This just means they need to be the first two dropdowns for the easy conditional setup.**

### The Ski review form on the other repository is up to date and a good reference.**

