# Errors

The Nusii API uses the following error codes:

Error Code | Meaning
---------- | -------
400 | Bad Request -- Your request could not be understood by the server due to malformed syntax.
401 | Unauthorized -- Your API key is wrong.
402 | Payment Required -- You have reached your active proposal limit. Please upgrade your plan.
403 | Forbidden -- The resource requested is hidden and for administrators only, or the member's role doesn't allow the requested change.
404 | Not Found -- The specified resource could not be found.
405 | Method Not Allowed -- You tried to access a resource with an invalid method.
406 | Not Acceptable -- You requested a format that isn't json.
410 | Gone -- The resource requested has been removed from our servers.
422 | Unprocessable Entity -- The request was well-formed but could not be processed: validation errors, a locked proposal (`proposal_locked`) or a status change in an update (`status_not_writable`).
429 | Too Many Requests -- You're requesting too many times.
500 | Internal Server Error -- We had a problem with our server. Try again later.
503 | Service Unavailable -- We're temporarily offline for maintenance. Please try again later.
