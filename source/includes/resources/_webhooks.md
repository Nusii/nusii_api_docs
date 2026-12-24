# Webhooks

With Nusii webhooks we can send your application requests when something interesting happens, like `Proposal Accepted`, `Proposal Viewed` etc.

## Webhook endpoint format

Every webhook uses the same structure. It will always be in a standard `POST` request with the object in the body.

The target url needs to be able to accept `Content Type`: `application/json` and `POST` requests. Any response other than a 2xx is considered a failed delivery. If we receive a `410 GONE` response, we will delete the webhook entirely.

The target url must be a public `http://` or `https://` URL on port 80 or 443. It can't point to `localhost`, a private, link-local or reserved IP address, a host name that doesn't resolve, or `nusii.com` and its subdomains. A host name is refused when any address it resolves to is not public. The same checks run again before every delivery: a URL that fails them is not requested, and the endpoint stays. The connection must open within 5 seconds, and the whole delivery, from the lookup to the last byte of the response, must finish within 15 seconds. Redirects aren't followed.

Parameter | Description
--------- | -------
event_name | The name of the event. `proposal_created`, `client_updated` etc.
The object | An hash that represents the object. The key is always the name of the object. "proposal", "client" etc

```json
  {
    "event_name": "proposal_created",
    "proposal": {
      "id": 30,
      "title": "Webdevelopment",
      ...
    }
  }
```

```javascript
// Receiving a webhook, e.g. in a Next.js route handler, Hono or Cloudflare Workers
import { parseWebhookEvent } from '@nusii/nusii';

export async function POST(request) {
  const event = parseWebhookEvent(await request.text());

  if (event.event_name === 'proposal_accepted') {
    console.log(`${event.proposal.title} was accepted`);
  }

  return new Response(null, { status: 204 });
}
```

```python
# Receiving a webhook, e.g. in a Flask app.
# With Django pass request.body, with FastAPI await request.body().
from flask import Flask, request
from nusii import parse_webhook_event

app = Flask(__name__)


@app.post("/webhooks/nusii")
def nusii_webhook():
    event = parse_webhook_event(request.get_data())

    if event["event_name"] == "proposal_accepted":
        print(f"{event['proposal']['title']} was accepted")

    return "", 204
```

```go
// Receiving a webhook with net/http
import (
	"io"
	"log"
	"net/http"

	"github.com/nusii/nusii-go"
)

http.HandleFunc("POST /webhooks/nusii", func(w http.ResponseWriter, r *http.Request) {
	body, _ := io.ReadAll(r.Body)
	event, err := nusii.ParseWebhookEvent(body)
	if err != nil {
		http.Error(w, err.Error(), http.StatusBadRequest)
		return
	}

	if event.EventName == nusii.WebhookEventProposalAccepted {
		log.Printf("%s was accepted", *event.Proposal.Title)
	}

	w.WriteHeader(http.StatusNoContent)
})
```

## Webhook endpoint errors

We consider all responses with `2xx` as successful. Any other response is considered a failed delivery, so make sure your endpoint responds with a 2xx. If we receive a `410 GONE`, the endpoint will get removed from our database.

A delivery whose connection does not open within 5 seconds, or that takes longer than 15 seconds, is a failed delivery and is not tried again. The endpoint stays. Redirects aren't followed, so use the URL that receives the request.

## Available webhooks

Event | Description
--------- | -------
proposal_created | Sends when a proposal is created
proposal_updated | Sends when a proposal is updated
proposal_destroyed | Sends when a proposal is deleted
proposal_accepted | Sends when a proposal is accepted
proposal_rejected | Sends when a proposal is rejected
proposal_sent | Sends when a proposal is sent
proposal_activity_client_viewed_proposal | Sends when your client views a proposal
client_created | Sends when client is created
client_updated | Sends when client is updated
client_destroyed | Sends when client is deleted


## Get all webhook endpoints

```shell--curl
curl -X GET \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H "Authorization: Token token=YOUR_API_KEY" \
  "https://app.nusii.com/api/v2/webhook_endpoints"
```

```shell--cli
nusii webhooks list
```

```ruby
require 'nusii-ruby'

Nusii.api_key = 'YOUR_API_KEY'
Nusii.user_agent = 'Your App Name (www.yourapp.com)'

Nusii::WebhookEndpoint.list(page: 1)
```

```php
use Nusii\Nusii;

$nusii = new Nusii('YOUR_API_KEY');

$nusii->webhookEndpoints()->list();
```

```javascript
import { Nusii } from '@nusii/nusii';

const nusii = new Nusii({ apiKey: 'YOUR_API_KEY' });

const { data: endpoints } = await nusii.webhookEndpoints.list();
```

```python
from nusii import Nusii

nusii = Nusii(api_key="YOUR_API_KEY")

endpoints = nusii.webhook_endpoints.list()
```

```go
import "github.com/nusii/nusii-go"

n, err := nusii.New(nusii.WithAPIKey("YOUR_API_KEY"))

endpoints, err := n.WebhookEndpoints.List(ctx, nil)
```

> The above command returns JSON structured like this:


```json
{
  "data": [
    {
      "id": "26",
      "type": "webhook_endpoints",
      "attributes": {
        "events": [
          "proposal_created",
          "client_updated"
        ], "target_url": "http://example.com/webhooks"
      }
    },
    {...}
  ],
  "meta": {
    "current_page": 2,
    "next_page": 3,
    "prev_page": 1,
    "total_pages": 4,
    "total_count": 89
  }
}
```

This endpoint retrieves all webhooks endpoints.

### HTTP Request

`GET https://app.nusii.com/api/v2/webhook_endpoints`

## Get a webhook endpoint

```shell--curl
curl -X GET \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H "Authorization: Token token=YOUR_API_KEY" \
  "https://app.nusii.com/api/v2/webhook_endpoints/:id"
```

```shell--cli
nusii webhooks get 100
```

```ruby
require 'nusii-ruby'

Nusii.api_key = 'YOUR_API_KEY'
Nusii.user_agent = 'Your App Name (www.yourapp.com)'

Nusii::WebhookEndpoint.get(100)
```

```php
use Nusii\Nusii;

$nusii = new Nusii('YOUR_API_KEY');

$nusii->webhookEndpoints()->get(100);
```

```javascript
import { Nusii } from '@nusii/nusii';

const nusii = new Nusii({ apiKey: 'YOUR_API_KEY' });

const endpoint = await nusii.webhookEndpoints.get(100);
```

```python
from nusii import Nusii

nusii = Nusii(api_key="YOUR_API_KEY")

endpoint = nusii.webhook_endpoints.get(100)
```

```go
import "github.com/nusii/nusii-go"

n, err := nusii.New(nusii.WithAPIKey("YOUR_API_KEY"))

endpoint, err := n.WebhookEndpoints.Get(ctx, 100)
```

> The above command returns JSON structured like this:

```json
{
  "data": {
    "id": "33",
    "type": "webhook_endpoints",
    "attributes": {
      "events": [
        "proposal_created",
        "client_created"
      ],
      "target_url": "http://example.com/webhooks"
    }
  }
}
```

This endpoint retrieves a single webhook endpoint

### HTTP Request

`GET https://app.nusii.com/api/v2/webhook_endpoints/:id`


## Create a webhook endpoint

```shell--curl
curl -X POST \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H "Authorization: Token token=YOUR_API_KEY" \
  -d '{"webhook_endpoint":{"target_url": "http://example.com","events": ["proposal_created", "client_created"]}}' \
  "https://app.nusii.com/api/v2/webhook_endpoints"
```

```shell--cli
nusii webhooks create --target-url "http://example.com" --events "proposal_created,client_created"
```

```ruby
require 'nusii-ruby'

Nusii.api_key = 'YOUR_API_KEY'
Nusii.user_agent = 'Your App Name (www.yourapp.com)'

Nusii::WebhookEndpoint.create(
  target_url: http://example.com,
  events: ['proposal_created', 'client_created']
)
```

```php
use Nusii\Nusii;

$nusii = new Nusii('YOUR_API_KEY');

$nusii->webhookEndpoints()->create([
    'target_url' => 'http://example.com',
    'events' => ['proposal_created', 'client_created'],
]);
```

```javascript
import { Nusii } from '@nusii/nusii';

const nusii = new Nusii({ apiKey: 'YOUR_API_KEY' });

const endpoint = await nusii.webhookEndpoints.create({
  target_url: 'http://example.com',
  events: ['proposal_created', 'client_created'],
});
```

```python
from nusii import Nusii

nusii = Nusii(api_key="YOUR_API_KEY")

endpoint = nusii.webhook_endpoints.create(
    target_url="http://example.com",
    events=["proposal_created", "client_created"],
)
```

```go
import "github.com/nusii/nusii-go"

n, err := nusii.New(nusii.WithAPIKey("YOUR_API_KEY"))

endpoint, err := n.WebhookEndpoints.Create(ctx, nusii.WebhookEndpointCreateParams{
	TargetURL: "http://example.com",
	Events: []nusii.WebhookEventName{
		nusii.WebhookEventProposalCreated,
		nusii.WebhookEventClientCreated,
	},
})
```

> The above command returns JSON structured like this:


```json
{
  "data": {
    "id": "34",
    "type": "webhook_endpoints",
    "attributes": {
      "events": [
        "proposal_created",
        "client_created"
      ],
      "target_url": "http://example.com"
    }
  }
}
```

This will return 201 Created and the current JSON representation of the webhook endpoint if the creation was a success.

### HTTP Request

`POST https://app.nusii.com/api/v2/webhook_endpoints`

### Attributes

Parameter | Mandatory | Type | Description
--------- | ------- | ----------- | -----------
target_url | yes | String | Destination url of the webhook request. A public `http://` or `https://` URL on port 80 or 443. `localhost`, private, link-local and reserved IP addresses, host names that don't resolve or that resolve to any non-public address, and `nusii.com` and its subdomains return `422 Unprocessable Entity` with a validation error on `target_url`
events | yes | String[] | An Array of string that represents the events you want to subscribe to.


## Delete a webhook endpoint

```shell--curl
curl -X DELETE \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H "Authorization: Token token=YOUR_API_KEY" \
  "https://app.nusii.com/api/v2/webhook_endpoints/:id"
```

```shell--cli
nusii webhooks delete 100
```

```ruby
require 'nusii-ruby'

Nusii.api_key = 'YOUR_API_KEY'
Nusii.user_agent = 'Your App Name (www.yourapp.com)'

endpoint = Nusii::WebhookEndpoint.get(100)
endpoint.destroy
```

```php
use Nusii\Nusii;

$nusii = new Nusii('YOUR_API_KEY');

$nusii->webhookEndpoints()->delete(100);
```

```javascript
import { Nusii } from '@nusii/nusii';

const nusii = new Nusii({ apiKey: 'YOUR_API_KEY' });

await nusii.webhookEndpoints.delete(100);
```

```python
from nusii import Nusii

nusii = Nusii(api_key="YOUR_API_KEY")

nusii.webhook_endpoints.delete(100)
```

```go
import "github.com/nusii/nusii-go"

n, err := nusii.New(nusii.WithAPIKey("YOUR_API_KEY"))

_, err = n.WebhookEndpoints.Delete(ctx, 100)
```

> The above command returns JSON structured like this:

```json
{
  "data": {
    "id": "34",
    "type": "webhook_endpoints",
    "attributes": {
      "events": [
        "proposal_created",
        "client_created"
      ],
      "target_url": "http://example.com"
    }
  }
}
```

This endpoint deletes a specific webhook_endpoint.

### HTTP Request

`DELETE https://app.nusii.com/api/v2/webhook_endpoints/:id`
