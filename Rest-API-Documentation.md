**Create Token**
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
    **Content:** `{ 
  {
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
    },
    }`
 
* **Error Response:**

  * **Code:** 501 SERVER INTERNAL ERROR <br />
    **Content:** `{ error : "token xxx creation failed" }`




    /**
     * Get all tokens from Token table.
     */
    app.get("/tokens", async function (req, res) {
        let tokens = await tokenService.getTokens();
        res.send(tokens);
    });


    /**
     * Create a Crowdsale.
     */
    app.post("/crowdsale", async function (req, res) {
        let result = await crowdsaleService.newCrowdsale(req.body);
        res.send(result);
    });

    /**
     * Deploy a Crowdsale contract.
     */
    app.post("/deploy", async function (req, res) {
        let tokenId = req.body.tokenId; 
        await buildUtil.makeBuildDir(tokenId);
        await buildUtil.prepContractDir(tokenId);
        await buildUtil.buildCrowdsaleContract(tokenId);

        let tokenObject = await tokenService.getTokenByTokenId(tokenId);
        let tokenJSON = tokenObject.toJSON();

        let crowdsaleObject = await crowdsaleService.getCrowdsaleByTokenId(tokenId);
        let crowdsaleJSON = crowdsaleObject.toJSON();

        await buildUtil.buildTokenContract(tokenId, tokenJSON.name, tokenJSON.symbol);

        await buildUtil.prepMergeDir(tokenId);
        await buildUtil.mergeCrowdsaleContract(tokenId);
        await buildUtil.deployCrowdsaleContract(tokenId, crowdsaleJSON);

        res.send('deployed');
    });



