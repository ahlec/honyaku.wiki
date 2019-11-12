I want to iterate REALLY quickly on this project and get an MVP version out right away. With this product, I want to start making use of it right away, and I imagine that the majority of the features will only come from iteration rather than planning from the start.

I'd like for the initial development time to take **one week**.

In order to make this aggressive schedule, we will make the following sacrifices:

* We don't need to worry about authentication;
* We don't need to worry about deployment;
* We don't need to worry about having the backend server + frontend server be controlled by the same script;
* We don't need to worry about database migrations;
* We don't need to worry about custom UI;
* We don't need to worry about modifying all of the data from the client. Specifically, we don't need:
  * Creating, deleting, or updating origins;
  * Deleting records;
  * Complicated queries;
  * Uploading images;
  * Supporting multiple official or user translations;
  * Furigana support (only Kanji is fine).

The MVP should contain the following actions:
* Creating a new record;
* Modifying a record;
* Adding a custom user translation;
* Adding an official translation;
* Filtering records:
  * All records;
  * Records that need user translation;
  * Records that need more data (eg, missing source data);
  * Records that are totally completed;
  * Records based on type (eg, "interesting"/"challenging"/etc)