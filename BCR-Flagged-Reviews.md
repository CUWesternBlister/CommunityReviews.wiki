# Admin Tool functionality. 
When a user chooses another for a brand and/or for a product, that review will be marked as flagged (1). This means that an admin needs to view and confirm the typed-in brand and/or product is legit. 
On approval, the brand and product will be added to the brand and product tables (without duplication). Then the review will be unflagged (0) and the filters should recognize this post's brand and product.
On denial, this review post will be flagged as denied (2) which means that the brand and/or the product is not legit. These reviews will not be filterable on brand and/or product. 

# How to use.
1. Community Reviews > BCR Flagged Reviews (there should be a red number that indicates the number of flagged reviews unless none exist)
2. select a radio button that corresponds to the review you want to work with. Next to the radio should be the id of the review, category info, brand info, product info, and a link to the review (to help decide if this is a legit product).
3. After selecting a radio, press the "Load Flagged Review" button at the bottom of the radios, so that the brand and product load into the fill-in dropdowns at the top.
4. the fill-in dropdowns should have the loaded brand and product of the selected review. 
> - The brand drop-down shows all of the brands so you can try to match the correct brand or you can type in the correct brand if there is an issue with the brand.   
> - This is the same with the product fill-in dropdown.
5. Once you have made corrections and are okay with the brand and product, then you can hit approve. If do not like the brand and/or product then you can hit deny.
6. This page should reload and the review you were working with should be gone.  

## Notes:
- this tool corrects metadata of Brands and Products so that the filtering works and Blister can build up their known list of products and brands.
- this tool does not correct the title or content of the post, so after correction, the review can be filtered and found but it might not be completely correct. 
- this tool can mark reviews with a denied (2) so that they are not able to be filtered by product or brand. There is no list or tool of denied reviews yet. It might be worth taking note of a review you plan to deny and hide them (make them private) on the All Community Reviews admin page. 