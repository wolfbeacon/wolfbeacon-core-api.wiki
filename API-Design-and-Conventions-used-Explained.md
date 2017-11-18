I've encountered interesting challenges while constructing this API. I felt this would be a good opportunity to jot down certain common questions building a REST API and include relevant explanations and justifications for their practices implemented here.

1. Asymmetrical Read-Write models : We create a `user` by just passing attributes such as `{"name":"John Doe", "email":"johndoe@xyz.com"} and other fields` in the POST Request but in the Response, we also include certain fields such as `id`, `created_at` etc. Is including additional fields in a Response good practice?. <br>*Yes, it seems so: https://stackoverflow.com/a/28025008/6278404*

