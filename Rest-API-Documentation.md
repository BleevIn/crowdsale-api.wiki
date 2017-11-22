# REST APIs:

* Create token
* Create a crowdsale
* Get All tokens
* Deploy crowdsale contract



[**Create Token**](Create token)
----
  Create a token.

* **URL**

  /token

* **Method:**

  `POST`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ token xxx created }`
 
* **Error Response:**

  * **Code:** 501 SERVER INTERNAL ERROR <br />
    **Content:** `{ error : "token xxx creation failed" }`

* **Sample data:**

  ```{
       name: "FacetCoin",
       symbol: "FCT"
     }
  ```

**Get All Tokens**
----
  Get information of all tokens.

* **URL**

  /tokens

* **Method:**

  `GET`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{{
        "name": "Facebook",
        "symbol": "FBK",
        "decimals": 18,
        "createdAt": "2017-11-14T23:30:32.864Z",
        "updatedAt": "2017-11-14T23:30:32.864Z",
        "objectId": "lQtFKaqwYd"
    },
    {
        "name": "FacetCoin",
        "symbol": "FCT",
        "decimals": 18,
        "createdAt": "2017-11-16T00:48:50.308Z",
        "updatedAt": "2017-11-16T00:48:50.308Z",
        "objectId": "n8zfoomOof"
    }}`
 
* **Error Response:**

  * **Code:** 501 SERVER INTERNAL ERROR <br />
    **Content:** `{ error : "token xxx creation failed" }`


**Create a Crowdsale contract**
----
  Create a Crowdsale contract.

* **URL**

  /token

* **Method:**

  `POST`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ crowdsale created }`
 
* **Error Response:**

  * **Code:** 501 SERVER INTERNAL ERROR <br />
    **Content:** `{ error : "crowedsale creation failed" }`

**Deploy a Crowdsale contract**
  ----
  Deploy a Crowdsale contract.

* **URL**

  /token

* **Method:**

  `POST`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ token xxx created }`
 
* **Error Response:**

  * **Code:** 501 SERVER INTERNAL ERROR <br />
    **Content:** `{ error : "token xxx creation failed" }`


 