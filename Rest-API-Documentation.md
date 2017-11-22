**Create Token**
----
  Create a token in Parse database.
* **URL**

  /token

* **Method:**

  `POST`
  
* **URL Params**

   None

* **Data Params**

   None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ token xxx created }`
 
* **Error Response:**

  * **Code:** 501 SERVER INTERNAL ERROR <br />
    **Content:** `{ error : "token xxx creation failed" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

* **Sample data:**

  ```{
       name: "FacetCoin",
       symbol: "FCT"
     }
  ```

    /**
     * Get all tokens from Token table.
     */
    app.get("/tokens", async function (req, res) {
        let tokens = await tokenService.getTokens();
        res.send(tokens);
    });

    /**
     * Get detailed info for single token.
     */
    app.get("/token", async function (req, res) {
        var tokenId = req.query.id;
        let token = await tokenService.getTokenDetail(tokenId);
        res.send(token);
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



