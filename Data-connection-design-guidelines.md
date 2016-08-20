***

#**This is an obsolete document.**

**Please refer to our "projects" API for accessing and returning data to Open Humans members.**

***

## Data source types

For importing data to Open Humans, there are three general scenarios for users:

* **"data pull" sources**: Sources which have a standard authorization and data access API. (This is more typical for commercial data holders.) Users can grant Open Humans access to data via the data source's API, and Open Humans can then query that API to **pull** data for that user. RunKeeper is an example of a "data pull" source.
* **"data push" sources**: Sources which don't have a standard API for authorization can instead using Open Humans as an OAuth2 provider. (This is more typical for research studies.) The user requests the data holder to **push** data to Open Humans, and instructs Open Humans to receive this data. Although OAuth2 is hosted by Open Humans, practically authorization is occurring when the data source is asked to push data. This process is an imitation of the process for a "data pull" source. American Gut, GoViral, and PGP are examples of "data push" sources.

  **_For our design, we want both of these to look like each other.  
The remainder of this document describes the general process, as well as details specific to either type._**

* **"data upload" sources**: Sources where the Open Humans must download data from the source, then upload it to Open Humans. We don't currently support this, but may do so in the future.

-----

### Connection process UX overview

#### Beginning a connection

Users can begin a connection in one of the following ways:
* **[data-push & data-pull]** On Open Humans, request a connection to the data source. Go to a connection authorization page on the data source site.
* **[data-push only]** Start on the connection authorization page on the data source site.

### Authorize data sharing

* **[data-push & data-pull]** On the data source website, the user authorizes Open Humans receiving access to their data. The user is then sent to Open Humans.

### Finalize data connection

* **[data-push & data-pull]** On the Open Humans website, Open Humans reviews the data that will be connected. The user must select "finalize connection" for the connection to be established and data import to begin.
* **[data-push only]** If the user began the process on the data source's website, they're offered a choice on where to go next: back to the data provider website, or to continue on Open Humans.

### Removing the connection

Users must be able to remove the connection, either through the data source's site or through the Open Humans site. Ideally both are available, but this isn't required. If one site can't perform this, it must provide a link to the page on the other site for performing this action.

* On Open Humans ("connections page"):
  * **[data-push & some data-pull]** The user selects "remove this connection".
  * **[some data-pull]** The user follows a link to data source's API permissions management page.
* On data-pull source:
  * **Option 1:** The user selects "remove this connection".
  * **Option 2:** The user follows a link to the Open Humans connections page.

### Overview of technical implementation

#### Data-push source using Open Humans OAuth2 API

##### Beginning a connection

When the user requests to connect to the data source on Open Humans, they go to a data authorization page on the data source website. This URL request's parameters contain a parameter `origin` that identifies the user's startpoint as Open Humans.

It's also possible for users to start the process at this page on the data source website. The absence of the `origin` parameter identifies the user as having started at the data source website.

##### Authorizing data sharing

The user authorizes Open Humans to have access. The data source sends the user back to Open Humans with OAuth2 parameters, which includes an identifier that identifies this data source to Open Humans. In addition, if the `origin` parameter was sent to the data source, this is included. e.g. `https://www.openhumans.org/oauth2/authorize/?(OAuth2 parameters)&origin=open-humans`

##### Finalize data sharing

The user reviews the data connection description and finalizes on Open Humans.

When the user finalizes, Open Humans sends them back to the data source website. As soon as the data source receives the user, the user is immediately redirected back to Open Humans. (i.e. the user may not notice that they revisited the data source website.)

In the URL request made to the data source, the user carries an OAuth2 code that the data source can use to push data into the Open Humans database. In addition, if the `origin` is included if it's been used in previous requests.

The data source should immediately exchange the code for an access token, and should automatically refresh the token as needed in the future. Then, the data source should immediately push "key data" to Open Humans. This may be the data itself, or identifiers or tokens that Open Humans can use to retrieve the data.

The user should be returned to Open Humans (`https://www.openhumans.org/member/me/research-data/`), with the `origin` parameter if that's in use. If the `origin` parameter is included (indicating the user started on Open Humans), the user remains on Open Humans. If the `origin` parameter is absent (indicating the user started on the data source's site), the user is offered a choice: return to the data source's website or remain on Open Humans.

##### Removing the connection

Open Humans offers the user the ability to remove the connection on their connections management page. Performing this connection removal results in removal of the "key data" in the Open Humans database, and de-authorization of the data source's access to the database (i.e. it can no longer record or change the key data). The data source can detect deauthorization has occurred if the access token is no longer valid and cannot be refreshed.

The data source may also (optionally) offer users the ability to remove the connection. If they do this, they must (a) first remove key data from the Open Humans database, and then (2) de-authorize themselves using the Open Humans deauthorization endpoint (sending POST with token, client_id, and client_secret parameters to `https://www.openhumans.org/oauth2/revoke_token/`).

If the data source doesn't offer this, it must direct the user to the connections page on Open Humans where the user can de-authorize the Open Humans connection.

Once a data connection is removed, the data source should revert to the original state: offering authorization of Open Humans data access. Users must proceed through the authorization process again to re-establish the connection.

#### Data-pull source w/ own authorization API

##### Beginning a connection

Users must start on Open Humans and request to connect to the data source. Open Humans sends the user to that data source's API endpoint for authorizing access. This URL request's parameters contain an identifier of Open Humans (e.g. `client_ID`) as the app requesting authorization.

##### Authorizing data sharing

The user authorizes Open Humans to have access. The data source's API sends the user back to Open Humans with a code that Open Humans can use for data access in the future. (Open Humans exchanges this code for an access token, and will automatically refresh the token as needed in the future.)

##### Finalize data sharing

The user reviews the data connection description and finalizes on Open Humans. Open Humans may import data once it records the connection as finalized.

_Note: for "data-pull" sources there are no technical interactions between Open Humans and the data source at this point. This step is included for a consistent design._

##### Removing the connection

Where possible, Open Humans offers users the ability to remove the connection on their connections management page. To perform this, the data-pull provide must have a deauthorization endpoint that Open Humans can use.

If this isn't possible, Open Humans instead directs the user to the page on the data source website where the user can de-authorize the Open Humans connection.