# API Endpoints
A list of API endpoints that this project has, might come in handy for writing other front-end applications.
All the API endpoints listed here are to be accessed using HTTP calls to the Web Service Project reverse proxy: `http://dmit.bulletplus.com/WebService_Mobile/webresources`

 _All data returned from back-end is in `JSON` format._
### Static pages
**All endpoints only respond to `GET` requests and return `200 OK` with `HTML` pages**
<a name="top"></a>
* `/entity.countryentity`
    * `/getQuantity`
        * Retrieve the quantity of an item in the E-Commerce Store
* `/commerce`
    * `/createECommerceTransactionRecord` 
        - Insert a new sales record (For E-Commerce Checkout)
    * `/createECommerceLineItemRecord` 
        - Insert a new line item record (For E-Commerce Checkout)
* `/entity.furnitureentity`
    * `/getFurnitureList` 
        - Retrieve a list of furniture (Furniture class) that belongs to a country
    * `/getFurnitureListByCategory` 
        - Retrieve a list of furniture (Furniture class) that belongs to a country of a category type
* `/entity.retailproductentity`
    * `/getRetailProductList` 
        - Retrieve a list of retail products (RetailProduct class) that belongs to a country
* `/entity.memberentity`
    * `/login` 
        - Login using `email` and `password`
    * `/getMember` 
        - Retrieve member details based on email
    * `/editMember` 
        - Update member details based on email
* `/entity.storeentity`
    * `/getQuantity` 
        - Retrieve the quantity of an item based on storeID and SKU

***
### `/entity.countryentity`
####`/getQuantity` 

* Usage: Retrieve the quantity of an item in the E-Commerce Store
* Method: `GET`
* QueryParams: `{countryID}`: Long, `{SKU}`: String
* Success: Returns Response object containing the `quantity` with `Status 200 OK`
* Error:  Returns Response object with `Status 404 NOT_FOUND`

<a href="#top">Back to top</a>

### `/commerce`
####`/createECommerceTransactionRecord` 
* Usage: Insert a new sales record (For E-Commerce Checkout)
* Method: `PUT`
* QueryParams: `{memberID}`: Long, `{amountPaid}`: Double, `{countryID}`: Long
* Success: Returns Response object containing the URI path with query param generatedKey=`GeneratedKey` of created Sales Record and `Status 201 CREATED`
* Error: Returns Response object with `Status 404 NOT_FOUND`

####`/createECommerceLineItemRecord` 

* Usage: Insert a new line item record (For E-Commerce Checkout)
* Method: `PUT`
* QueryParams: `{salesRecordID}`: Long, `{itemEntityID}`: Long, `{quantity}`: Integer, `{countryID}`: Long
* Success: Returns Response object containing the URI path with query param result=`1` and `Status 201 CREATED`
* Error: Returns Response object with `Status 404 NOT_FOUND`

<a href="#top">Back to top</a>

### `/entity.furnitureentity`
####`/getFurnitureList` 
* Usage: Retrieve a list of furniture (Furniture class) that belongs to a country
* Method: `GET`
* QueryParams: `{countryID}`: Long
* Success: Returns Response object containing `List<Furniture>` with `Status 200 OK`
* Error: Returns Response object with `Status 404 NOT_FOUND`
<pre>
`List<Furniture>`
[
{
"SKU":"F_TD_01",
"category":"Tables & Desks",
"description":"Pre-drilled holes for legs, for easy assembly.",
"height":60,
"id":69,
"imageUrl":"/IS3102_Project-war/img/products/F_TD_01.jpg",
"length":100,
"name":"LINMON",
"price":100.0,
"type":"Furniture",
"width":74
},
{
"SKU":"F_BM_21",
"category":"Beds & Mattresses",
"description":"The 4 large drawers give you an extra storage space under the bed.",
"height":47,
"id":70,
"imageUrl":"/IS3102_Project-war/img/products/F_BM_21.jpg",
"length":206,
"name":"BRIMNES",
"price":300.0,
"type":"Furniture",
"width":158
},
{
"SKU":"F_ST_69",
"category":"Study",
"description":"You can use the furniture as a room divider because it looks good from every angle. Choose whether you want to place it vertically or horizontally and use it as a shelf or sideboard.",
"height":100,
"id":944,
"imageUrl":"/IS3102_Project-war/img/products/F_ST_69.jpg",
"length":39,
"name":"NORRASEN",
"price":30.0,
"type":"Furniture",
"width":147
}
]
</pre>

####`/getFurnitureListByCategory` 

* Usage: Retrieve a list of furniture (Furniture class) that belongs to a country of a category type
* Method: `GET`
* QueryParams: `{countryID}`: Long, `{category}`: String
* Success: Returns Response object containing `List<Furniture>` with `Status 200 OK`
* Error: Returns Response object with `Status 404 NOT_FOUND`
<pre>
`List<Furniture>`
[
{
"SKU":"F_TD_01",
"category":"Tables & Desks",
"description":"Pre-drilled holes for legs, for easy assembly.",
"height":60,
"id":69,
"imageUrl":"/IS3102_Project-war/img/products/F_TD_01.jpg",
"length":100,
"name":"LINMON",
"price":100.0,
"type":"Furniture",
"width":74
},
{
"SKU":"F_TD_02",
"category":"Tables & Desks",
"description":"The table top in tempered glass is stain resistant and easy to clean.",
"height":52,
"id":71,
"imageUrl":"/IS3102_Project-war/img/products/F_TD_02.jpg",
"length":99,
"name":"GLASHOLM",
"price":120.0,
"type":"Furniture",
"width":71
},
{
"SKU":"F_TD_03",
"category":"Tables & Desks",
"description":"Pre-drilled holes for legs, for easy assembly.",
"height":60,
"id":751,
"imageUrl":"/IS3102_Project-war/img/products/F_TD_03.jpg",
"length":120,
"name":"HISSMON",
"price":119.0,
"type":"Furniture",
"width":75
}
]
</pre>

<a href="#top">Back to top</a>

### `/entity.retailproductentity`
####`/getRetailProductList` 
* Usage: Retrieve a list of retail products (RetailProduct class) that belongs to a country
* Method: `GET`
* QueryParams: `{countryID}`: Long
* Success: Returns Response object containing `List<RetailProduct>` with `Status 200 OK`
* Error: Returns Response object with `Status 404 NOT_FOUND`
<pre>
`List<RetailProduct>`
[
{
"SKU":"RP_CH_1",
"category":"Chocolate",
"description":"Molten Chocolate Cake at Chili's Grill & Bar",
"id":2301,
"imageUrl":"/IS3102_Project-war/img/products/RP_CH_1.jpg",
"name":"KitKat",
"price":3.0,
"type":"Retail Product"
},
{
"SKU":"RP_CH_2",
"category":"Chocolate",
"description":"A NEW addition to the BOOST range is Cadbury BOOST NUTS. ",
"id":4551,
"imageUrl":"/IS3102_Project-war/img/products/RP_CH_2.jpg",
"name":"Mars",
"price":2.0,
"type":"Retail Product"
},
{
"SKU":"RP_CH_3",
"category":"Chocolate",
"description":"Just try to resist!",
"id":4552,
"imageUrl":"/IS3102_Project-war/img/products/RP_CH_3.jpg",
"name":"Brunos",
"price":2.0,
"type":"Retail Product"
}
]
</pre>

<a href="#top">Back to top</a>

### `/entity.memberentity`
####`/login` 

* Usage: Login using email and password
* Method: `GET`
* QueryParams: `{email}`: String, `{password}`: String
* Success: Returns a Response object containing the `email` with `Status 200 OK`
* Error: Returns a Response object with `Status 401 UNAUTHORIZED`

####`/getMember` 

* Usage: Retrieve member details based on email
* Method: `GET`
* QueryParams: `{email}`: String
* Success: Returns a Response object containing the `Member` entity with `Status 200 OK`
* Error: Returns a Response object with `Status 401 UNAUTHORIZED`

<pre>
Member
{
"address":"31 Tanglin Halt Road, Singapore 141031",
"age":24,
"city":"Singapore",
"cumulativeSpending":0.0,
"email":"superman@hotmail.com",
"id":8351,"income":4000,
"loyaltyPoints":0,
"name":"Superman",
"phone":"82881619",
"securityAnswer":"Wonderwoman",
"securityQuestion":1
}
</pre>

####`/editMember` 

* Usage: Update member details based on email
* Method: `POST`
* QueryParams: `{email}`: String, `{password}`: String
* Success: Returns a Response object with `Status 200 OK`
* Error: Returns a Response object with `Status 404 NOT FOUND`

The codes below are provided to assist you for authenticating the member login.

<pre>
    public String generatePasswordSalt() {
        byte[] salt = new byte[16];
        try {
            SecureRandom sr = SecureRandom.getInstance("SHA1PRNG");
            sr.nextBytes(salt);
        } catch (NoSuchAlgorithmException ex) {
            System.out.println("\nServer failed to generate password salt.\n" + ex);
        }
        return Arrays.toString(salt);
    }

    public String generatePasswordHash(String salt, String password) {
        String passwordHash = null;
        try {
            password = salt + password;
            MessageDigest md = MessageDigest.getInstance("MD5");
            md.update(password.getBytes());
            byte[] bytes = md.digest();
            StringBuilder sb = new StringBuilder();
            for (int i = 0; i 'less than' bytes.length; i++) {
                sb.append(Integer.toString((bytes[i] & 0xff) + 0x100, 16).substring(1));
            }
            passwordHash = sb.toString();
        } catch (NoSuchAlgorithmException ex) {
            System.out.println("\nServer failed to hash password.\n" + ex);
        }
        return passwordHash;
    }
</pre>

<a href="#top">Back to top</a>

### `/entity.storeentity`
####`/getQuantity` 

* Usage: Retrieve the quantity of an item based on storeID and SKU
* Method: `GET`
* QueryParams: `{storeID}`: Long, `{SKU}`: String
* Success: Returns a Response object containing `quantity` with `Status 200 OK`
* Error: Returns a Response object with `Status 404 NOT_FOUND`

<a href="#top">Back to top</a>