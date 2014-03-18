* GET $(BASEURL)/client/version returns latest client version (so we can check for updates in the eclipse plugin)
* POST $(BASEURL)/user creates user and returns new unique ID
* DEL/GET $(BASEURL)/user/$id removes user and associated record/returns user and time summary on server
* POST/GET $(BASEURL)/user/$id/intervals

Legacy: Provide method for manual export in case of no internet access