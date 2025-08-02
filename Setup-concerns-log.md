* double check bcrypt complexity for api mode
* key assumption - this will run over https & client knows how to store safely (for example in a secure cookie)
* token expiration considerations around security?
* send token for existing session to client, mitigate session fixation attacks https://owasp.org/www-community/attacks/Session_fixation
* is Digest::SHA1.hexdigest([ Time.now, rand ].join) ok for session tokens?

