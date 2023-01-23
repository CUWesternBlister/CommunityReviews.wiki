## Review form table (wp_bcr_review_forms). The id and name of the form need to be registered in the bcr_review_form table so that the hook recognizes to collect and work with that form's submissions.   
###  Elementor form:
1. On the edit form with elementor view at the top of the "Form Fields" section, the "Form Name" field needs to match a row in the wp_bcr_review_forms table with a unique id.
2. On the edit form with elementor view, at the bottom of the "Additional Options" section, the "Form ID" field needs to match the id in the wp_bcr_review_forms table.  
###  Fluent form:
1. When creating a fluent form, an ID will be automatically assigned to the form which can be seen from the "Editor" view of a fluent form. It will look like: ["fluentform id = #"]. The # is the id needed to be added to the wp_bcr_review_forms table.
2. To the left of the "Editor" table, there will be another tab with a pencil icon and the name of the form. This can be clicked on to edit the name of the form. This will be the name that needs to be inserted with the id in the wp_bcr_review_forms table.

## Questions Table (wp_bcr_questions). The questions in forms need to share an id with questions in the wp_bcr_questions table so that the review can be written. The hook for submissions give question id to answer content, so we need the question IDs to get the actual questions.
###  Elementor form:
1. When adding a new question, you need to navigate to the "Advanced" tab that is right next to the "Content" tab that you will be on. In the "Advanced" tab there is a field called "ID" this is where you need to enter the ID that is in the wp_bcr_questions table that is associated with the same question.
###  Fluent form:
1. When adding a new question, you will be on a section named after the type of question (for example: "Dropdown" or "Checkbox"). At the bottom, there is another section called "Advanced Options", in this section the field called "Name Attribute" is where you need to enter the ID that is in the wp_bcr_questions table that is associated with the same question.
2. Each question needs a unique value for "Name Attribute", so when adding conditional questions the dependent/following question will have a "Name  Attribute" in the form of ID followed by "_#" (for example: "28_1", "28_2", "28_3" etc.). 
