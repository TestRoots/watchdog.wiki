* GET $(BASEURL)/client/version returns latest client version (so we can check for updates in the eclipse plugin)
* GET $(BASEURL)/user/new returns new unique ID
* DEL/GET $(BASEURL)/user/$id removes user/returns user and time summary on server
* POST/GET $(BASEURL)/user/$id/agreement documents check for collecting his personal info
* POST/GET $(BASEURL)/user/$id/info transfer user data (such as company, ..., wants to participate in prize)
* POST $(BASEURL)/user/$id/intervals

Legacy: Provide method for manual export in case no internet access?