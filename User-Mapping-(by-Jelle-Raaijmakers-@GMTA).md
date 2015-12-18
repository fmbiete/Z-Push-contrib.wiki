Only username transformations are supported, as opposed to the mapping supported in the configuration which supports username, password and domain transformation.

Mappings are created and removed by z-push-admin. The full name of the backend is used.

## Command examples:

    ./z-push-admin.php -a ...
          map -u username@domain.tld -b BackendIMAP -m username_domain
          map -u username@domain.tld -b BackendCalDAV -m other_user_name
          unmap -u username@domain.tld -b BackendIMAP


## Use case:
I have a number of users that connect through the combined backend with their IMAP, CalDAV and CardDAV services. These last two are served by OwnCloud, which allows users to change their password but not their username. 

**The username is not the same in the IMAP and CalDAV/CardDAV systems.**

There are a number of other systems out there which make it difficult to change usernames, and a simple username transformation mapping as proposed by this commit would have been immensely useful.

## Notes:
This mapping does **require that all the user's passwords are identical across all backends** as I'm not planning on storing my users' passwords in the configuration for obvious reasons. However, this could be further expanded with a "domain" mapping.