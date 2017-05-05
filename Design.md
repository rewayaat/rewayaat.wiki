Rewayaat is a Spring Boot application that exposes an API for searching narrations stored in a Elastic Search index. The API entry point resides in the ```NarrationsController``` class, which accepts a query and a result page number. This API returns a list of matching ```HadithObject``` instances, which is consumed by the front-end to render the display.

![Clarity Views Diagram](https://api.clarityviews.io/v1/github/Zir0-93/rewayaat?branch=master&file=Zir0-93-rewayaat-c1083f9/rewayaat/src/main/java/com/rewayaat/web/core/QueryStringQueryResult.java)
