# creating a new form.
## "Admin Field Label" conventions
* input the version/wording of the question you want to be displayed above the answer to the question on the review/custom post.
* For the title questions make this input with the following (these will not display on review, but are useful for debugging and formating the title):
> * Brand Field(s) = "brand"
> * Product Field(s) = "product"
> * Model-Year Field = "model-year"
> * Ski Length Field = "ski length"
## "Container Class" conventions (under advanced options):
* type (css class): {title, testingConditions, multipleChoice, testimony}
> * text field's admin field label = "testimony"
> * multiple choice field's admin field label = "multipleChoice"
> * checkbox field's admin field label = "testingConditions"
* if title question: title_position# 
> * length question admin field label = "title_3" 
> * model-year question admin field label = "title_4"
* if the title question is a conditional question: title_position#_conditional
> * for brand title admin field label: "title_1_conditionalBrand" 
> * for product title admin field label: "title_2_conditionalProduct"
### The "Container Class" is an admin input to specify custom styling, which is what we are doing by entering the name of our CSS class in this input. 