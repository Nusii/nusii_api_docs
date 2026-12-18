# Proposals

## Get all Proposals

```shell--curl
curl -X GET \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H "Authorization: Token token=YOUR_API_KEY" \
  "https://app.nusii.com/api/v2/proposals"

# Get only accepted proposals
curl -X GET \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H "Authorization: Token token=YOUR_API_KEY" \
  "https://app.nusii.com/api/v2/proposals?status=accepted"

# Get only draft proposals
curl -X GET \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H "Authorization: Token token=YOUR_API_KEY" \
  "https://app.nusii.com/api/v2/proposals?status=draft"

# Get proposals sent to a specific recipient
curl -X GET \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H "Authorization: Token token=YOUR_API_KEY" \
  "https://app.nusii.com/api/v2/proposals?recipient_email=alice@example.com"

# Get proposals sent to any of multiple recipients
curl -X GET \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H "Authorization: Token token=YOUR_API_KEY" \
  "https://app.nusii.com/api/v2/proposals?recipient_emails=alice@example.com,bob@example.com,carol@example.com"
```

```shell--cli
nusii proposals list

# Get only accepted proposals
nusii proposals list --status accepted

# Get only draft proposals
nusii proposals list --status draft
```

```ruby
require 'nusii-ruby'

Nusii.api_key = 'YOUR_API_KEY'
Nusii.user_agent = 'Your App Name (www.yourapp.com)'

# Get all proposals
Nusii::Proposal.list(page: 1)

# Get only accepted proposals
Nusii::Proposal.list(page: 1, status: 'accepted')

# Get only draft proposals
Nusii::Proposal.list(page: 1, status: 'draft', archived: false)
```

```php
use Nusii\Nusii;

$nusii = new Nusii('YOUR_API_KEY');

// Get all proposals
$nusii->proposals()->list(page: 1);

// Get only accepted proposals
$nusii->proposals()->list(status: 'accepted', page: 1);

// Get only draft proposals
$nusii->proposals()->list(status: 'draft', archived: false, page: 1);
```

```javascript
import { Nusii } from '@nusii/nusii';

const nusii = new Nusii({ apiKey: 'YOUR_API_KEY' });

// Get all proposals
await nusii.proposals.list({ page: 1 });

// Get only accepted proposals
await nusii.proposals.list({ status: 'accepted' });

// Get only draft proposals
await nusii.proposals.list({ status: 'draft' });

// Get proposals sent to a specific recipient
await nusii.proposals.list({ recipient_email: 'alice@example.com' });

// Get proposals sent to any of multiple recipients
await nusii.proposals.list({
  recipient_emails: ['alice@example.com', 'bob@example.com', 'carol@example.com'],
});
```

```python
from nusii import Nusii

nusii = Nusii(api_key="YOUR_API_KEY")

# Get all proposals
nusii.proposals.list(page=1)

# Get only accepted proposals
nusii.proposals.list(status="accepted")

# Get only draft proposals
nusii.proposals.list(status="draft")

# Get proposals sent to a specific recipient
nusii.proposals.list(recipient_email="alice@example.com")

# Get proposals sent to any of multiple recipients
nusii.proposals.list(
    recipient_emails=["alice@example.com", "bob@example.com", "carol@example.com"],
)
```

```go
import "github.com/nusii/nusii-go"

n, err := nusii.New(nusii.WithAPIKey("YOUR_API_KEY"))

// Get all proposals
n.Proposals.List(ctx, &nusii.ProposalListParams{Page: 1})

// Get only accepted proposals
n.Proposals.List(ctx, &nusii.ProposalListParams{Status: nusii.ProposalStatusAccepted})

// Get only draft proposals
n.Proposals.List(ctx, &nusii.ProposalListParams{Status: nusii.ProposalStatusDraft})

// Get proposals sent to a specific recipient
n.Proposals.List(ctx, &nusii.ProposalListParams{RecipientEmail: "alice@example.com"})

// Get proposals sent to any of multiple recipients
n.Proposals.List(ctx, &nusii.ProposalListParams{
	RecipientEmails: []string{"alice@example.com", "bob@example.com", "carol@example.com"},
})
```

> The above command returns JSON structured like this:

```json
{
  "data": [
    {
      "id": "126",
      "type": "proposals",
      "attributes": {
        "title": "Webdesign yourwebsite.com",
        "account_id": 3,
        "status": "draft",
        "public_id": "-NqDAkiqpiFLuuw",
        "prepared_by_id": 3,
        "client_id": 5,
        "sender_id": null,
        "currency": "USD"
      },
      "relationships": {
        "sections": {
          "data": [
            {
              "id": "414",
              "type": "sections"
            }
          ]
        }
      }
    }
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

This endpoint retrieves all proposals.

### HTTP Request

`GET https://app.nusii.com/api/v2/proposals`

### Query Parameters

Parameter | Default | Description
--------- | ------- | -----------
status | null | If not set retrieves all proposals, Possible states are `draft`, `pending`, `accepted`, `rejected`, or `clarification`
statuses[] | null | Array form of `status`, to filter by several statuses at once.
query | null | Search by title, document number, public id, or the client's name, business, or email.
archived | false | If set to true, the result will only include archived proposals.
recipient_email | null | Filter by recipient email address. Supports comma-separated emails to match proposals sent to any of the listed addresses (up to 30).
recipient_emails | null | Alias for `recipient_email`. Filter by one or more comma-separated recipient email addresses (up to 30). Returns proposals sent to any of the listed addresses.
created_at_after | null | Only proposals created after this date. Also available: `created_at_before`, `sent_at_after`, `sent_at_before`, `expires_at_after`, `expires_at_before`, `accepted_at_after`, `accepted_at_before`.
no_activity_client_view_proposal | null | If set to true, only proposals that have never been viewed by a client.

## Get a proposal

```shell--curl
curl -X GET \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H "Authorization: Token token=YOUR_API_KEY" \
  "https://app.nusii.com/api/v2/proposals/:id"
```

```shell--cli
nusii proposals get 100
```

```ruby
require 'nusii-ruby'

Nusii.api_key = 'YOUR_API_KEY'
Nusii.user_agent = 'Your App Name (www.yourapp.com)'

Nusii::Proposal.get(100)
```

```php
use Nusii\Nusii;

$nusii = new Nusii('YOUR_API_KEY');

$nusii->proposals()->get(100);
```

```javascript
import { Nusii } from '@nusii/nusii';

const nusii = new Nusii({ apiKey: 'YOUR_API_KEY' });

const proposal = await nusii.proposals.get(100);
```

```python
from nusii import Nusii

nusii = Nusii(api_key="YOUR_API_KEY")

proposal = nusii.proposals.get(100)
```

```go
import "github.com/nusii/nusii-go"

n, err := nusii.New(nusii.WithAPIKey("YOUR_API_KEY"))

proposal, err := n.Proposals.Get(ctx, 100)
```

> The above command returns JSON structured like this:

```json
{
  "data": {
    "id": "126",
    "type": "proposals",
    "attributes": {
      "title": "Webdesign yourwebsite.com",
      "account_id": 3,
      "status": "draft",
      "public_id": "-NqDAkiqpiFLuuw",
      "prepared_by_id": 3,
      "client_id": 5,
      "sender_id": null,
      "currency": "USD"
    },
    "relationships": {
      "sections": {
        "data": [
          {
            "id": "414",
            "type": "sections"
          }
        ]
      },
      "recipients": {
        "data": [
          {
            "id": "1",
            "type": "recipients"
          }
        ]
      }
    }
  }
}
```

This endpoint retrieves a single proposal. Recipients appear as id/type references under `relationships`.

### HTTP Request

`GET https://app.nusii.com/api/v2/proposals/:id`


## Create a proposal

```shell--curl
curl -X POST \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H "Authorization: Token token=YOUR_API_KEY" \
  -d '{"proposal": {"client_id": 100, "title": "Webdesign yourwebsite.com"}}' \
  "https://app.nusii.com/api/v2/proposals"
```

```shell--cli
nusii proposals create --client-id 100 --title "Webdesign yourwebsite.com"
```

```ruby
require 'nusii-ruby'

Nusii.api_key = 'YOUR_API_KEY'
Nusii.user_agent = 'Your App Name (www.yourapp.com)'

Nusii::Proposal.create(
  title: 'Webdesign yourwebsite.com',
  client_id: 100
)
```

```php
use Nusii\Nusii;

$nusii = new Nusii('YOUR_API_KEY');

$nusii->proposals()->create([
    'title' => 'Webdesign yourwebsite.com',
    'client_id' => 100,
]);
```

```javascript
import { Nusii } from '@nusii/nusii';

const nusii = new Nusii({ apiKey: 'YOUR_API_KEY' });

const proposal = await nusii.proposals.create({
  title: 'Webdesign yourwebsite.com',
  client_id: 100,
});
```

```python
from nusii import Nusii

nusii = Nusii(api_key="YOUR_API_KEY")

proposal = nusii.proposals.create(
    title="Webdesign yourwebsite.com",
    client_id=100,
)
```

```go
import "github.com/nusii/nusii-go"

n, err := nusii.New(nusii.WithAPIKey("YOUR_API_KEY"))

proposal, err := n.Proposals.Create(ctx, nusii.ProposalCreateParams{
	Title:    nusii.String("Webdesign yourwebsite.com"),
	ClientID: nusii.Int(100),
})
```

> The above command returns JSON structured like this:

```json
{
  "data": {
    "id": "126",
    "type": "proposals",
    "attributes": {
      "title": "Webdesign yourwebsite.com",
      "account_id": 3,
      "status": "draft",
      "public_id": "-NqDAkiqpiFLuuw",
      "prepared_by_id": 3,
      "client_id": 5,
      "sender_id": null,
      "currency": "USD"
    },
    "relationships": {
      "sections": {
        "data": [
          {
            "id": "414",
            "type": "sections"
          }
        ]
      }
    }
  }
}
```

This will return 201 Created and the current JSON representation of the proposal if the creation was a success.

### HTTP Request

`POST https://app.nusii.com/api/v2/proposals`

### Attributes

Parameter | Mandatory | Type | Description
--------- | ------- | ----------- | -----------
title | no | String | Title of the proposal
client_id | no | ID | Client ID
template_id | no | ID | If set, all the sections are copied over from the template
document_section_title | no | String | Title of the documents section.
prepared_by_id | no | ID | The team member the proposal is prepared by. Anyone may pass their own user ID; another member's ID needs an owner, an administrator or a custom role with the Manage team members permission, otherwise the request returns <code>403 Forbidden</code>
expires_at | no | DateTime | Date the proposal expires
display_date | no | DateTime | By Default the date displayed on the proposal is the sent date. This can be overwritten with the display_date
report | no | Boolean | This turns the proposal into a report. Default: false
exclude_total | no | Boolean | This excludes the total from the proposal. Default: false
exclude_total_in_pdf | no | Boolean | This excludes the total from the proposal. Default: false
theme | no | String | Theme of the proposal. Default: the account's default theme ('classic' if none is set)
status | no | String | Status of the proposal (`draft`, `pending`, `accepted`, `rejected`, or `clarification`). Default: draft
payment_percentage | no | Number | Percentage of the total requested as payment on acceptance.
archived_at | no | DateTime | Archives the proposal when set.

## Update a proposal

```shell--curl
curl -X PUT \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H "Authorization: Token token=YOUR_API_KEY" \
  -d '{"title": "Webdesign yourwebsite.com"}' \
  "https://app.nusii.com/api/v2/proposals/:id"
```

```shell--cli
nusii proposals update 100 --title "Webdesign yourwebsite.com"
```

```ruby
require 'nusii-ruby'

Nusii.api_key = 'YOUR_API_KEY'
Nusii.user_agent = 'Your App Name (www.yourapp.com)'

proposal = Nusii::Proposal.get(100)
proposal.title = 'Webdesign yourwebsite.com'
proposal.save
```

```php
use Nusii\Nusii;

$nusii = new Nusii('YOUR_API_KEY');

$nusii->proposals()->update(100, [
    'title' => 'Webdesign yourwebsite.com',
]);
```

```javascript
import { Nusii } from '@nusii/nusii';

const nusii = new Nusii({ apiKey: 'YOUR_API_KEY' });

const proposal = await nusii.proposals.update(100, {
  title: 'Webdesign yourwebsite.com',
});
```

```python
from nusii import Nusii

nusii = Nusii(api_key="YOUR_API_KEY")

proposal = nusii.proposals.update(100, title="Webdesign yourwebsite.com")
```

```go
import "github.com/nusii/nusii-go"

n, err := nusii.New(nusii.WithAPIKey("YOUR_API_KEY"))

proposal, err := n.Proposals.Update(ctx, 100, nusii.ProposalUpdateParams{
	Title: nusii.String("Webdesign yourwebsite.com"),
})
```

> The above command returns JSON structured like this:

```json
{
  "data": {
    "id": "126",
    "type": "proposals",
    "attributes": {
      "title": "Webdesign yourwebsite.com",
      "account_id": 3,
      "status": "draft",
      "public_id": "-NqDAkiqpiFLuuw",
      "prepared_by_id": 3,
      "client_id": 5,
      "sender_id": null,
      "currency": "USD"
    },
    "relationships": {
      "sections": {
        "data": [
          {
            "id": "414",
            "type": "sections"
          }
        ]
      }
    }
  }
}
```

This will return 200 OK and the current JSON representation of the proposal if the update was a success.

<aside class="warning">
The status can't be changed with an update. A proposal becomes <code>pending</code> when you <a href="#send-a-proposal">send it</a>, and <code>accepted</code> or <code>rejected</code> when your client answers on the proposal page. A status change returns <code>422 Unprocessable Entity</code> with the error <code>status_not_writable</code>. Sending the current status back unchanged is fine.
</aside>

<aside class="notice">
A proposal that is accepted, or that a client signed, is locked: updating or deleting it, and changing its sections, line items or taxes, returns <code>422 Unprocessable Entity</code> with the error <code>proposal_locked</code>. Unlock the proposal in Nusii to change it.
</aside>

### HTTP Request

`PUT https://app.nusii.com/api/v2/proposals/:id`

### Attributes

Parameter | Mandatory | Type | Description
--------- | ------- | ----------- | -----------
title | no | String | Title of the proposal
client_id | no | ID | Client ID
document_section_title | no | String | Title of the documents section.
prepared_by_id | no | ID | The team member the proposal is prepared by. Changing it needs an owner, an administrator or a custom role with the Manage team members permission, otherwise the request returns <code>403 Forbidden</code>; sending the current value is always fine
expires_at | no | DateTime | Date the proposal expires
display_date | no | DateTime | By Default the date displayed on the proposal is the sent date. This can be overwritten with the display_date
report | no | Boolean | This turns the proposal into a report. Default: false
exclude_total | no | Boolean | This excludes the total from the proposal. Default: false
exclude_total_in_pdf | no | Boolean | This excludes the total from the proposal. Default: false
theme | no | String | Theme of the proposal. Default: the account's default theme ('classic' if none is set)
status | no | String | Read only: send the current status back or leave it out. A different status returns `422` with `status_not_writable`.
payment_percentage | no | Number | Percentage of the total requested as payment on acceptance.
archived_at | no | DateTime | Archives the proposal when set.

## Delete a proposal

```shell--curl
curl -X DELETE \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H "Authorization: Token token=YOUR_API_KEY" \
  "https://app.nusii.com/api/v2/proposals/:id"
```

```shell--cli
nusii proposals delete 100
```

```ruby
require 'nusii-ruby'

Nusii.api_key = 'YOUR_API_KEY'
Nusii.user_agent = 'Your App Name (www.yourapp.com)'

proposal = Nusii::Proposal.get(100)
proposal.destroy
```

```php
use Nusii\Nusii;

$nusii = new Nusii('YOUR_API_KEY');

$nusii->proposals()->delete(100);
```

```javascript
import { Nusii } from '@nusii/nusii';

const nusii = new Nusii({ apiKey: 'YOUR_API_KEY' });

await nusii.proposals.delete(100);
```

```python
from nusii import Nusii

nusii = Nusii(api_key="YOUR_API_KEY")

nusii.proposals.delete(100)
```

```go
import "github.com/nusii/nusii-go"

n, err := nusii.New(nusii.WithAPIKey("YOUR_API_KEY"))

_, err = n.Proposals.Delete(ctx, 100)
```

> The above command returns JSON structured like this:

```json
{
  "data": {
    "id": "126",
    "type": "proposals",
    "attributes": {
      "title": "Webdesign yourwebsite.com",
      "account_id": 3,
      "status": "draft",
      "public_id": "-NqDAkiqpiFLuuw",
      "prepared_by_id": 3,
      "client_id": 5,
      "sender_id": null,
      "currency": "USD"
    }
  }
}
```

This endpoint deletes a specific proposal. A locked proposal (accepted, or signed by a client) can't be deleted: the request returns `422 Unprocessable Entity` with the error `proposal_locked`.

### HTTP Request

`DELETE https://app.nusii.com/api/v2/proposals/:id`

## Archive a proposal

```shell--curl
curl -X PUT \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H "Authorization: Token token=YOUR_API_KEY" \
  "https://app.nusii.com/api/v2/proposals/:id/archive"
```

```shell--cli
nusii proposals archive 100
```

```ruby
require 'nusii-ruby'

Nusii.api_key = 'YOUR_API_KEY'
Nusii.user_agent = 'Your App Name (www.yourapp.com)'

# TODO not implemented yet
```

```php
use Nusii\Nusii;

$nusii = new Nusii('YOUR_API_KEY');

$nusii->proposals()->archive(100);
```

```javascript
import { Nusii } from '@nusii/nusii';

const nusii = new Nusii({ apiKey: 'YOUR_API_KEY' });

await nusii.proposals.archive(100);
```

```python
from nusii import Nusii

nusii = Nusii(api_key="YOUR_API_KEY")

nusii.proposals.archive(100)
```

```go
import "github.com/nusii/nusii-go"

n, err := nusii.New(nusii.WithAPIKey("YOUR_API_KEY"))

_, err = n.Proposals.Archive(ctx, 100)
```

> The above command returns JSON structured like this:

```json
{
  "data": {
    "id": "126",
    "type": "proposals",
    "attributes": {
      "title": "Webdesign yourwebsite.com",
      "account_id": 3,
      "status": "draft",
      "public_id": "-NqDAkiqpiFLuuw",
      "prepared_by_id": 3,
      "client_id": 5,
      "sender_id": null,
      "currency": "USD",
      "archived_at": "2019-01-01T10:00:00.000Z"
    }
  }
}
```

This endpoint archives a specific proposal.

### HTTP Request

`PUT https://app.nusii.com/api/v2/proposals/:id/archive`

## Send a proposal

> Send to a single email (legacy):

```shell--curl
curl -X PUT \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H "Authorization: Token token=YOUR_API_KEY" \
  -d '{"email": "your_client@email.com", "subject": "Your Proposal"}' \
  "https://app.nusii.com/api/v2/proposals/:id/send_proposal"
```

```shell--cli
nusii proposals send 100 --email "your_client@email.com" --subject "Your Proposal"
```

```ruby
require 'nusii-ruby'

Nusii.api_key = 'YOUR_API_KEY'
Nusii.user_agent = 'Your App Name (www.yourapp.com)'

# TODO not implemented yet
```

```php
use Nusii\Nusii;

$nusii = new Nusii('YOUR_API_KEY');

$nusii->proposals()->send(100,
    email: 'your_client@email.com',
    subject: 'Your Proposal'
);
```

```javascript
import { Nusii } from '@nusii/nusii';

const nusii = new Nusii({ apiKey: 'YOUR_API_KEY' });

const result = await nusii.proposals.send(100, {
  email: 'your_client@email.com',
  subject: 'Your Proposal',
});
```

```python
from nusii import Nusii

nusii = Nusii(api_key="YOUR_API_KEY")

result = nusii.proposals.send(
    100,
    email="your_client@email.com",
    subject="Your Proposal",
)
```

```go
import "github.com/nusii/nusii-go"

n, err := nusii.New(nusii.WithAPIKey("YOUR_API_KEY"))

result, err := n.Proposals.Send(ctx, 100, nusii.ProposalSendParams{
	Email:   nusii.String("your_client@email.com"),
	Subject: nusii.String("Your Proposal"),
})
```

> Send to multiple recipients:

```shell--curl
curl -X PUT \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H "Authorization: Token token=YOUR_API_KEY" \
  -d '{
    "subject": "Your Proposal",
    "message": "Please review the attached proposal.",
    "sender_email": "sender@example.com",
    "recipients": [
      { "name": "Alice", "email": "alice@example.com", "eligible_to_sign": true },
      { "name": "Bob", "email": "bob@example.com", "eligible_to_sign": false }
    ]
  }' \
  "https://app.nusii.com/api/v2/proposals/:id/send_proposal"
```

```shell--cli
nusii proposals send 100 \
  --subject "Your Proposal" \
  --message "Please review the attached proposal." \
  --sender-email "sender@example.com" \
  --recipients '[{"name": "Alice", "email": "alice@example.com", "eligible_to_sign": true}, {"name": "Bob", "email": "bob@example.com", "eligible_to_sign": false}]'
```

```ruby
require 'nusii-ruby'

Nusii.api_key = 'YOUR_API_KEY'
Nusii.user_agent = 'Your App Name (www.yourapp.com)'

# TODO not implemented yet
```

```php
use Nusii\Nusii;

$nusii = new Nusii('YOUR_API_KEY');

// Send to multiple recipients is not yet
// supported in the PHP library.
// Use the single email method above instead.
```

```javascript
import { Nusii } from '@nusii/nusii';

const nusii = new Nusii({ apiKey: 'YOUR_API_KEY' });

const result = await nusii.proposals.send(100, {
  subject: 'Your Proposal',
  message: 'Please review the attached proposal.',
  sender_email: 'sender@example.com',
  recipients: [
    { name: 'Alice', email: 'alice@example.com', eligible_to_sign: true },
    { name: 'Bob', email: 'bob@example.com', eligible_to_sign: false },
  ],
});
```

```python
from nusii import Nusii

nusii = Nusii(api_key="YOUR_API_KEY")

result = nusii.proposals.send(
    100,
    subject="Your Proposal",
    message="Please review the attached proposal.",
    sender_email="sender@example.com",
    recipients=[
        {"name": "Alice", "email": "alice@example.com", "eligible_to_sign": True},
        {"name": "Bob", "email": "bob@example.com", "eligible_to_sign": False},
    ],
)
```

```go
import "github.com/nusii/nusii-go"

n, err := nusii.New(nusii.WithAPIKey("YOUR_API_KEY"))

result, err := n.Proposals.Send(ctx, 100, nusii.ProposalSendParams{
	Subject:     nusii.String("Your Proposal"),
	Message:     nusii.String("Please review the attached proposal."),
	SenderEmail: nusii.String("sender@example.com"),
	Recipients: []nusii.ProposalRecipient{
		{Name: "Alice", Email: "alice@example.com", EligibleToSign: nusii.Bool(true)},
		{Name: "Bob", Email: "bob@example.com", EligibleToSign: nusii.Bool(false)},
	},
})
```

> The above command returns JSON structured like this:

```json
{
  "status": "sent",
  "sent_at": "2026-03-02T17:27:54.000Z",
  "sender_id": 42,
  "sender_name": "Michael Koper"
}
```

This will return 200 OK and the current JSON representation.

If you have reached the active proposal limit for your plan, the API will return a `402 Payment Required` error:

```json
{
  "error": "You have reached your active proposal limit. Please upgrade your plan to continue sending proposals."
}
```


You can send a proposal to a single email using the `email` parameter, or to multiple recipients using the `recipients` array. When `recipients` is provided, `email` is ignored. A maximum of 10 recipients can be specified per request.

If neither `sender_id` nor `sender_email` is provided, the sender defaults to the account owner.

### HTTP Request

`PUT https://app.nusii.com/api/v2/proposals/:id/send_proposal`

### Attributes

Parameter | Mandatory | Type | Description
--------- | ------- | ----------- | -----------
email | no | String | Email of the client. Required when `recipients` is not provided.
recipients | no | Array | Array of recipient objects (see below). When provided, `email` is ignored. Maximum 10 recipients.
cc | no | String | CC Email recipients. Need to be comma separated if contains multiple emails.
bcc | no | String | BCC Email recipients. Need to be comma separated if contains multiple emails.
subject | no | String | Subject of the email
message | no | String | Body of the email
save_email_template | no | Boolean | Save `subject` and `message` as the sender's default proposal send email template. Needs permission to change the sender's email templates: your own, or everyone's for Owners, Administrators and custom roles with Manage everyone's email templates. Default: false
sender_id | no | ID | ID of the sender
sender_email | no | String | Fetches the Sender associated with that email. This is ignored when sender_id is set.

### Recipient Object

Parameter | Mandatory | Type | Description
--------- | ------- | ----------- | -----------
name | yes | String | Recipient's display name
email | yes | String | Recipient's email address
eligible_to_sign | no | Boolean | Whether this recipient can sign the proposal. Default: false
