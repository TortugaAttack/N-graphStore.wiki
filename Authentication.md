Security is very important and thus N-graphStore can be locked up. 
You have 3 methods to secure N-graphStore.

* None (which is obviously only if you want to test it)
* Basic (Using basic authentication to login users)
* Form (Update API is not reachable any more only by using the frontend or csrf token) (DEFAULT)

N-graphStore provides a small User managment system where admins and users can be added and removed.

Updates and Uploads are User protected (But you can also protect the sparql endpoint).

Creating Users can only be done by admins. 

The initial admin has the credentials: 

**User:** _admin_

**Password:** _&*#uphsd8906823o&*F^SDAG8o_


Every password is hashed to SHA256 first and then will be encrypted with bcrypt using 11 rounds so even if the database gets lost, it would be hart to achieve the passwords (as long as users do not use 'password' or such)