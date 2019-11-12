# Project Prototype | Team 11

## API Description:
Amazon Product Advertising APIs provides many operations. For our project we will use the ItemSearch operation, that has many parameters that returns an Item object with item attributes.

## Item Search:
The user will be able to search for items by entering a string. The backend will return to the user an Id and title of the item that was found in the Amazon APIs. 
After that, the user will be able to click on any row from the items list to get all the details for the item that they clicked on. The backend will return to the following:
* Id.
* Picture.
* Title.
* Manufacturer.
* ProductGroup.
* Link to the Amazon page.

## URL
https://webdev-neu-backend.herokuapp.com/swagger-ui.html

https://wbdv-team11-prototype-frontend.herokuapp.com/
## Example
1: curl -X GET "https://webdev-neu-backend.herokuapp.com/api/amazon/product/?searchText=Harry" -H "accept: */*"


Result :
[
  {
    "id": "tt1201607",
    "title": "Harry Potter and the Deathly Hallows: Part 2",
    "urlPictureSmall": "https://m.media-amazon.com/images/M/MV5BMjIyZGU4YzUtNDkzYi00ZDRhLTljYzctYTMxMDQ4M2E0Y2YxXkEyXkFqcGdeQXVyNTIzOTk5ODM@._V1_SX300.jpg"
  }
]

2: curl -X GET "https://webdev-neu-backend.herokuapp.com/api/amazon/product/tt1201607" -H "accept: */*"


Result:
{
  "id": "tt1201607",
  "title": "Harry Potter and the Deathly Hallows: Part 2",
  "author": "David Yates",
  "manufacturer": "USA, UK",
  "productGroup": "Movie",
  "url": "https://m.media-amazon.com/images/M/MV5BMjIyZGU4YzUtNDkzYi00ZDRhLTljYzctYTMxMDQ4M2E0Y2YxXkEyXkFqcGdeQXVyNTIzOTk5ODM@._V1_SX300.jpg",
  "largeImageUrl": "https://m.media-amazon.com/images/M/MV5BMjIyZGU4YzUtNDkzYi00ZDRhLTljYzctYTMxMDQ4M2E0Y2YxXkEyXkFqcGdeQXVyNTIzOTk5ODM@._V1_SX300.jpg"
}