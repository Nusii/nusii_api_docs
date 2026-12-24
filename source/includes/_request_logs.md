# Request Logs

Every request made to the API is logged and viewable in the app under [Settings → AI and API → Activity → API](https://app.nusii.com/settings/api_logs), so you can see exactly what your integration is sending and debug it when something looks off.

For each request we record:

- The HTTP method and path
- The request parameters
- The response status and JSON response body
- The duration and user agent
- The API token that made the request

You can filter the list by API token (including revoked tokens), and click any request to see its full parameters and response. Response bodies are truncated at 64 KB.

You can see the logs from the last 30 days, or 90 days on the Business and Enterprise plans. Viewing them requires the "View API logs" permission, so account owners can control which team members have access.
