## Welcome to the code-jammers-backend wiki!

This wiki will walk you through on how to test all the present APIs in <a href="https://github.com/devcareer/code-jammers-backend" target="_blank">code jammers backend</a> repo.

KeyNote: The APIs are well-validated. It's best to follow the error messages to get an understanding when something is not working as it should.

You can learn more about the project and how to get started here: https://github.com/devcareer/code-jammers-backend/blob/develop/README.md

1. ### To sign up:<br>
   POST `http://localhost:3000/api/v1/users/signup`

```
{
	"email": "funmi@gmail.com", // you can put your real email.
	"password": "123456",
	"username": "funmibaby"
}
```
A verification email will be sent to your email, open the email and click on the `verify me` button.

2. ### To sign in:<br>
   POST `http://localhost:3000/api/v1/users/signin`

```
{
	"email": "funmi@gmail.com",
	"password": "123456"
}
```
3. ### To reset password:<br>
   POST `http://localhost:3000/api/v1/users/recover`

```
{
	"email": "funmi@gmail.com"
}
```
Then in the email gotten, click on the `reset password` button and copy the link on the page.

Then:
    POST `http://localhost:3000<the copied link>`

```
{
	"newPassword": "123456"
}
```

4. ### To update profile:<br>
   PATCH `http://localhost:3000/api/v1/user-profile`
  - Authentication required after sign up/in: Bearer token
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

```
{
    "firstName": "Ufuoma",
    "lastName": "Ogodo",
    "profilePicture": "https://www.instagram.com/_bellogo/"
}
```

5. ### To sign up with google<be>
       http://localhost:3000/api/v1/auth/google/signup

6. ### To sign in with google<be>
       http://localhost:3000/api/v1/auth/google/signin


7. ### To subscribe to the newsletter<br>
   POST `http://localhost:3000/api/v1/newsletter/subscribe`

```
{
   "firstName": "Funmilayo",
   "email": "funmi@gmail.com"
}
```

8. ### To make an admin send newsletters<br>
   POST `http://localhost:3000/api/v1/newsletter/admin/create_newsletter`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of an admin, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia


```
{
    "title": "What is Lorem Ipsum?",
    "message": "Lorem Ipsum is simply dummy text of the printing"
}
```

9. ### To unsubscribe from the newsletter<br>
   GET `http://localhost:3000/api/v1/newsletter/unsubscribe/:email`

10. ### For an admin to add a country<br>
   POST `http://localhost:3000/api/v1/admin/country`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of an admin, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia


```
{
     "nameOfCountry": "Ghana",
     "gallery": "https://image.shutterstock.com/image-illustration/togo-flag-silk-260nw-419363206.jpg",
     "capital": "Lome",
     "population": 205,
     "officialLanguage": "English",
     "region": "West Africa",
     "currency": "CFA franc"
}
```
11. ### For an admin to update a country<br>
    PATCH `http://localhost:3000/api/v1/admin/country/:countryId`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of an admin, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia


```
{
     "nameOfCountry": "Togo",
     "gallery": "https://image.shutterstock.com/image-illustration/togo-flag-silk-260nw-419363206.jpg",
     "capital": "Lome",
     "population": 205,
     "officialLanguage": "English",
     "region": "West Africa",
     "currency": "CFA franc"
}
```

12. ### For an admin to delete a country<br>
    DELETE `http://localhost:3000/api/v1/admin/country/:countryId`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of an admin, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

13. ### For any user to get a country<be>
    GET `http://localhost:3000/api/v1/country/:countryId`

14. ### For any user to get all countries<br>
    GET `http://localhost:3000/api/v1/countries`

15. ### For an admin to add a state<be>
    POST `http://localhost:3000/api/v1/admin/state/:countryId`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of an admin, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

```
{
    "name": "Kano",
    "capital": "Ibadan",
    "gallery": "https://en.wikipedia.org/wiki/Lusaka#/mediaJPG"
}
```

16. ### For an admin to update a state<br>
    PATCH `http://localhost:3000/api/v1/admin/state/:stateId`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of an admin, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

```
{
    "name": "Kano",
    "capital": "Kano",
    "gallery": "https://en.wikipedia.org/wiki/Lusaka#/mediaJPG"
}
```

17. ### For an admin to delete a state<br>
    DELETE `http://localhost:3000/api/v1/admin/state/:stateId`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of an admin, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

18. ### For any user to get a state<br>
    GET `http://localhost:3000/api/v1/state/:stateId`

19. ### For any user to get all states<be>
    GET `http://localhost:3000/api/v1/states`

20. ### For an admin to add a tourist center<br>
    POST `http://localhost:3000/api/v1/admin/tourist-center/:countryId`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of an admin, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

```
{
    "name": "Robben Island Museumm",
    "location": "Cape Town",
    "gallery": "https://www.fodors.com/assets/destinations/45/robben-island-prison-robben-island-cape-town-south-africa_main.jpg",
    "about": "Robben Island is an island in Table Bay, 6.9 kilometres west of the coast of Bloubergstrand, north of Cape Town, South Africa. It takes its name from the Dutch word for seals, hence the Dutch/Afrikaans name Robbeneiland, which translates to Seal Island"
}

```

21. ### For an admin to update a tourist center<br>
    PATCH `http://localhost:3000/api/v1/admin/tourist-center/:tourist-centerId`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of an admin, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

```
{
    "name": "Robben Island Museum",
    "location": "Cape Town",
    "gallery": "https://www.fodors.com/assets/destinations/45/robben-island-prison-robben-island-cape-town-south-africa_main.jpg",
    "about": "Robben Island is an island in Table Bay, 6.9 kilometres west of the coast of Bloubergstrand, north of Cape Town, South Africa. It takes its name from the Dutch word for seals, hence the Dutch/Afrikaans name Robbeneiland, which translates to Seal Island"
}

```

22. ### For an admin to delete a tourist center<br>
    DELETE `http://localhost:3000/api/v1/admin/tourist-center/:tourist-centerId`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of an admin, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

23. ### For any user to get a tourist center<br>
    GET `http://localhost:3000/api/v1/tourist-center/:tourist-centerId`

24. ### For any user to get all tourist centers<br>
    GET `http://localhost:3000/api/v1/tourist-centers`

25. ### For an admin to add an ethnic group<br>
    POST `http://localhost:3000/api/v1/admin/ethnic-group/:ethnic-group-Id`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of an admin, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

```
{
            "name": "Igbo",
            "festivals": "New Yamm Festival",
            "dressing": "In the old days, some Igbo women celebrated their feast in ekwerike clothing. In other words, they tied thick fabric around their waist. Others preferred painting their bodies with ufle, nzu, edo, uri and other colored ornaments (instead of wearing clothing) and decorating their waist with bead accessories.",
            "language": "Igbo",
            "gallery": "https://unsplash.com/photos/eS_aZA5S42Y",
            "culturalPractices": "The Igbo people have a traditional religious belief that there is one creator, called ‘Chineke’ or ‘Chukwu’. The creator can be approached through many other deities and spirits in the form of natural objects, most commonly through the god of thunder called ‘Amadioha’."
}
```

26. ### For an admin to update an ethnic group<br>
    PATCH `http://localhost:3000/api/v1/admin/ethnic-group/:ethnic-group-Id`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of an admin, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

```
{
            "name": "Igbo",
            "festivals": "New Yam Festival",
            "dressing": "In the old days, some Igbo women celebrated their feast in ekwerike clothing. In other words, they tied thick fabric around their waist. Others preferred painting their bodies with ufle, nzu, edo, uri and other colored ornaments (instead of wearing clothing) and decorating their waist with bead accessories.",
            "language": "Igbo",
            "gallery": "https://unsplash.com/photos/eS_aZA5S42Y",
            "culturalPractices": "The Igbo people have a traditional religious belief that there is one creator, called ‘Chineke’ or ‘Chukwu’. The creator can be approached through many other deities and spirits in the form of natural objects, most commonly through the god of thunder called ‘Amadioha’."
}
```

27. ### For an admin to delete an ethnic group<be>
    DELETE `http://localhost:3000/api/v1/admin/ethnic-group/:ethnic-group-Id`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of an admin, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

28. ### For any user to get an ethnic group<be>
    GET `http://localhost:3000/api/v1/ethnic-group/:ethnic-group-id`

29. ### For any user to get all ethnic groups<be>
    GET `http://localhost:3000/api/v1/ethnic-groups`
 
30. ### For an admin to add a type of food<be>
    POST `http://localhost:3000/api/v1/admin/food/:food-Id`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of an admin, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

```
{
    "foodName": "Nsh",
    "methodOfPreparation": "Nshima is the staple carbohydrate of Zambia. It is made from corn that is processed into a fine white powder called ‘mealie meal’. It is cooked by mixing the corn meal with water which is brought to the boil as porridge (similar to grits). More cornmeal is added until it develops a thicker texture. The cornmeal can be substituted for cassava, sorghum and millet. Nshima is served with a protein (usually meat or fish) and one or two vegetables. Nshima can be enjoyed at any of the many traditional restaurants in Zambia as well as at boutique hotels.",
    "gallery":"https://images.unsplash.com/photo-1482049016688-2d3e1b311543?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=500&q=60"
}
```

31. ### For an admin to update a type of food<br>
    PATCH `http://localhost:3000/api/v1/admin/food/:food-Id`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of an admin, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

```
{
    "foodName": "Nsh",
    "methodOfPreparation": "Nshima is the staple carbohydrate of Zambia. It is made from corn that is processed into a fine white powder called ‘mealie meal’. It is cooked by mixing the corn meal with water which is brought to the boil as porridge (similar to grits). More cornmeal is added until it develops a thicker texture. The cornmeal can be substituted for cassava, sorghum and millet. Nshima is served with a protein (usually meat or fish) and one or two vegetables. Nshima can be enjoyed at any of the many traditional restaurants in Zambia as well as at boutique hotels. ",
    "gallery":"https://images.unsplash.com/photo-1482049016688-2d3e1b311543?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=500&q=60"
}
```

32. ### For an admin to delete a type of food<br>
    DELETE `http://localhost:3000/api/v1/admin/food/::food-Id`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of an admin, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

33. ### For any user to get a type of food<br>
    GET `http://localhost:3000/api/v1/food/:food-Id`

34. ### For any user to get all types of foods<be>
    GET `http://localhost:3000/api/v1/food`
 
35. ### For an admin to add a historical fact<be>
    POST `http://localhost:3000/api/v1/admin/historical-food/:historical-fact-Id`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of an admin, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

```
{
  "location": "Lekki",
  "about": "Write anything about Lekki here",
  "gallery": "put gallery URL here"
 }

```

36. ### For an admin to update a historical fact<be>
    PATCH `http://localhost:3000/api/v1/admin/historical-food/:historical-fact-Id`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of an admin, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

```
{
  "location": "Lekki",
  "about": "Write anything about Lekki here",
  "gallery": "put gallery URL here"
 }

```

37. ### For an admin to delete a historical fact<be>
    DELETE `http://localhost:3000/api/v1/admin/historical-food/:historical-fact-Id`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of an admin, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

38. ### For anyone to get a historical fact<be>
    GET `http://localhost:3000/api/v1/historical-fact/:historical-fact-Id`

39. ### For anyone to get all historical facts<be>
    GET `http://localhost:3000/api/v1/historical-fact`

40. ### For anyone to get all historical facts by location<be>
    GET `http://localhost:3000/api/v1/historical-fact/location/:locationName`

41. ### For a user to add a comment<be>
    POST `http://localhost:3000/api/v1/comment/:related-id`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of any user, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

```
{
  "comment": "I love this place in Lekki, I was there in..."
 }
```

42. ### For a user to get one comment<be>
    GET `http://localhost:3000/api/v1/comment/<comment-id>`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of any user, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia


43. ### For a user to get all comments<be>
    GET `http://localhost:3000/api/v1/comments`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of any user, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

44. ### For a user to update a comment<be>
    PATCH `http://localhost:3000/api/v1/comment/<comment-id>`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of any user, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

```
{
  "comment": "I love this place in Lekki, I was there in March this year.",
  "relatedId": "<the-related-id>"
 }
```

45. ### For a user to delete a comment<be>
    DELETE `http://localhost:3000/api/v1/comment/<comment-id>`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of any user, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

46. ### For an admin to deactivate a user<be>
    POST `http://localhost:3000/api/v1/admin/deactivate-user/:<user-id>`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of an admin, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

47. ### For an admin to activate a user<be>
    POST `http://localhost:3000/api/v1/admin/activate-user/:<user-id>`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of an admin, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

48. ### For an admin to add music<be>
    POST `http://localhost:3000/api/v1/admin/music/:music-id`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of any user, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

```
{
    "category": "Afrobeat",
    "gallery": "https://s3.amazonaws.com/allaboutjazz/photos/a_large/14527396bb98bcb8b452e1a422196975.jpg",
    "information": "Afrobeat is a music genre which involves the combination of elements of West African musical styles such as fuji music, Yoruba, and highlife with American funk and jazz influences, with a focus on chanted vocals, complex intersecting rhythms, and percussion. "
}
```

49. ### For an admin to update music<be>
    PATCH `http://localhost:3000/api/v1/admin/music/:music-id`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of any user, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

```
{
    "category": "Afrobeat",
    "gallery": "https://s3.amazonaws.com/allaboutjazz/photos/a_large/14527396bb98bcb8b452e1a422196975.jpg",
    "information": "Afrobeat is a music genre which involves the combination of elements of West African musical styles such as fuji music, Yoruba, and highlife with American funk and jazz influences, with a focus on chanted vocals, complex intersecting rhythms, and percussion. "
}
```

50. ### For an admin to delete music<be>
    DELETE `http://localhost:3000/api/v1/admin/music/:music-id`
  - Authentication required after sign up/in: Bearer token
  - Make sure the sign in details are that of any user, _you can check the seeders file in the database folder_
  - Add the token gotten from sign up/in to the Bearer field of postman/insomnia

51. ### For any user to get music<be>
    GET `http://localhost:3000/api/v1/music/:music-id`

52. ### For any user to get all musics<be>
    GET `http://localhost:3000/api/v1/music`
 
 