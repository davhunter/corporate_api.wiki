Application used to demonstrate some MuleSoft-related activities, including dependency on Deloitte's **error handling helper**.

# Note
The application needs some parameters to be set in the Anypoint startup process, for the Twitter API's security (`twitter.apikey`, `twitter.apisecret`, `twitter.accesstoken`, and `twitter.accesstokensecret`.) These values used to be set in property files, but it was an obvious security problem, so the settings were removed, and the codes were reset in Twitter, so that the values (which would have been in GitHub's history) are no longer relevant.