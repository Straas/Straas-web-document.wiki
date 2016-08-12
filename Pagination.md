# Basics of Pagination
To start with, there are 2 points StraaS developers need to know about pagination:

* Different API calls may respond with different defaults. The related default values are specified in the header section of list api.
* You can specify how many items to receive (up to a maximum of 100);
Information about pagination is provided in the Link header of an API call. Two variables are provided, `page` and `per_page`, which help client developer to handle the page listing easily.