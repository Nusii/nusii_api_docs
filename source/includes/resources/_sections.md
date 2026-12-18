# Sections

## Get all sections

```shell--curl
curl -X GET \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H "Authorization: Token token=YOUR_API_KEY" \
  "https://app.nusii.com/api/v2/sections"
```

```shell--cli
nusii sections list --proposal-id 126
```

```ruby
require 'nusii-ruby'

Nusii.api_key = 'YOUR_API_KEY'
Nusii.user_agent = 'Your App Name (www.yourapp.com)'

Nusii::Section.list(page: 1)
```

```php
use Nusii\Nusii;

$nusii = new Nusii('YOUR_API_KEY');

$nusii->sections()->list(proposalId: 126, page: 1);
```

```javascript
import { Nusii } from '@nusii/nusii';

const nusii = new Nusii({ apiKey: 'YOUR_API_KEY' });

// Line items of cost sections are included as section.line_items
const { data: sections } = await nusii.sections.list({ proposal_id: 126, page: 1 });
```

```python
from nusii import Nusii

nusii = Nusii(api_key="YOUR_API_KEY")

# Line items of cost sections are included as section["line_items"]
sections = nusii.sections.list(proposal_id=126, page=1)
```

```go
import "github.com/nusii/nusii-go"

n, err := nusii.New(nusii.WithAPIKey("YOUR_API_KEY"))

// Line items of cost sections are included as section.LineItems
sections, err := n.Sections.List(ctx, &nusii.SectionListParams{ProposalID: 126, Page: 1})
```

> The above command returns JSON structured like this:

```json
{
  "data": [
    {
      "id": "164",
      "type": "sections",
      "attributes": {
        "currency": "GBP",
        "account_id": 3,
        "proposal_id": 124,
        "template_id": null,
        "title": "Introduction",
        "name": null,
        "body": "Lorem ipsum",
        "position": 0,
        "reusable": false,
        "section_type": "cost",
        "created_at": "2017-03-03T12:23:37.686Z",
        "updated_at": "2017-03-03T12:23:45.828Z",
        "page_break": false,
        "optional": false,
        "selected": false,
        "include_total": false,
        "total_in_cents": 50000,
        "total_formatted": "£500.00",
        "maximum_total_in_cents": null,
        "maximum_total_formatted": null
      },
      "relationships": {
        "line_items": {
          "data": [
            {
              "id": "76",
              "type": "line_items"
            }
          ]
        }
      }
    },
    {...}
  ],
  "meta": {
    "current_page": 1,
    "next_page": 2,
    "prev_page": null,
    "total_pages": 2,
    "total_count": 48
  }
}
```

Without `proposal_id` or `template_id`, this endpoint returns your account's reusable sections. Pass one of those parameters to list a proposal's or a template's sections instead. For cost sections, the line item objects are always included in the top-level `included` array.

<aside class="notice">
<code>total_in_cents</code> is the section total using the low end of any price range line items. When the section contains <a href="#price-ranges">price ranges</a>, <code>maximum_total_in_cents</code> and <code>maximum_total_formatted</code> carry the high end of the total; they are <code>null</code> when the total is not a range. When it contains <a href="#choice-line-items">choice line items</a>, the total only sums the options that are currently selected (or marked as mandatory).
</aside>

### HTTP Request

`GET https://app.nusii.com/api/v2/sections`

### Query Parameters

Parameter | Default | Description
--------- | ------- | -----------
proposal_id | null | If set retrieves all sections of the proposal.
template_id | null | If set retrieves all sections of the template.

## Get a section

```shell--curl
curl -X GET \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H "Authorization: Token token=YOUR_API_KEY" \
  "https://app.nusii.com/api/v2/sections/:id"
```

```shell--cli
nusii sections get 100
```

```ruby
require 'nusii-ruby'

Nusii.api_key = 'YOUR_API_KEY'
Nusii.user_agent = 'Your App Name (www.yourapp.com)'

Nusii::Section.get(100)
```

```php
use Nusii\Nusii;

$nusii = new Nusii('YOUR_API_KEY');

$nusii->sections()->get(100);
```

```javascript
import { Nusii } from '@nusii/nusii';

const nusii = new Nusii({ apiKey: 'YOUR_API_KEY' });

const section = await nusii.sections.get(100);
```

```python
from nusii import Nusii

nusii = Nusii(api_key="YOUR_API_KEY")

section = nusii.sections.get(100)
```

```go
import "github.com/nusii/nusii-go"

n, err := nusii.New(nusii.WithAPIKey("YOUR_API_KEY"))

section, err := n.Sections.Get(ctx, 100)
```

> The above command returns JSON structured like this:

```json
{
  "data": {
    "id": "164",
    "type": "sections",
    "attributes": {
      "currency": "GBP",
      "account_id": 3,
      "proposal_id": 126,
      "template_id": null,
      "title": "Introduction",
      "name": null,
      "body": "<p>Hello {{ client.first_name }}</p>",
      "position": 0,
      "reusable": false,
      "section_type": "cost",
      "created_at": "2017-03-03T12:23:37.686Z",
      "updated_at": "2017-03-03T12:23:45.828Z",
      "page_break": false,
      "optional": false,
      "selected": false,
      "include_total": false,
      "total_in_cents": 50000,
      "total_formatted": "£500.00",
      "maximum_total_in_cents": null,
      "maximum_total_formatted": null
    },
    "relationships": {
      "line_items": {
        "data": [
          {
            "id": "76",
            "type": "line_items"
          }
        ]
      }
    }
  }
}

```

This endpoint retrieves a single section

### HTTP Request

`GET https://app.nusii.com/api/v2/sections/:id`

## Create a section

```shell--curl
curl -X POST \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H "Authorization: Token token=YOUR_API_KEY" \
  -d '{"section": {"title": "Introduction"}}' \
  "https://app.nusii.com/api/v2/sections"
```

```shell--cli
nusii sections create --proposal-id 126 --title "Introduction"
```

```ruby
require 'nusii-ruby'

Nusii.api_key = 'YOUR_API_KEY'
Nusii.user_agent = 'Your App Name (www.yourapp.com)'

Nusii::Section.create(
  title: 'Introduction'
)
```

```php
use Nusii\Nusii;

$nusii = new Nusii('YOUR_API_KEY');

$nusii->sections()->create([
    'proposal_id' => 126,
    'title' => 'Introduction',
]);
```

```javascript
import { Nusii } from '@nusii/nusii';

const nusii = new Nusii({ apiKey: 'YOUR_API_KEY' });

const section = await nusii.sections.create({
  proposal_id: 126,
  title: 'Introduction',
});
```

```python
from nusii import Nusii

nusii = Nusii(api_key="YOUR_API_KEY")

section = nusii.sections.create(
    proposal_id=126,
    title="Introduction",
)
```

```go
import "github.com/nusii/nusii-go"

n, err := nusii.New(nusii.WithAPIKey("YOUR_API_KEY"))

section, err := n.Sections.Create(ctx, nusii.SectionParams{
	ProposalID: nusii.Int(126),
	Title:      nusii.String("Introduction"),
})
```

> The above command returns JSON structured like this:

```json
{
  "data": {
    "id": "164",
    "type": "sections",
    "attributes": {
      "currency": "GBP",
      "account_id": 3,
      "proposal_id": 126,
      "template_id": null,
      "title": "Introduction",
      "name": "Introduction",
      "body": null,
      "position": 0,
      "reusable": false,
      "section_type": "cost",
      "created_at": "2017-03-03T12:23:37.686Z",
      "updated_at": "2017-03-03T12:23:45.828Z",
      "page_break": false,
      "optional": false,
      "selected": false,
      "include_total": false,
      "total_in_cents": 50000,
      "total_formatted": "£500.00",
      "maximum_total_in_cents": null,
      "maximum_total_formatted": null
    },
    "relationships": {
      "line_items": {
        "data": [
          {
            "id": "76",
            "type": "line_items"
          }
        ]
      }
    }
  }
}

```

This will return 201 Created and the current JSON representation of the section if the creation was a success.

### HTTP Request

`POST https://app.nusii.com/api/v2/sections`

### Attributes

Parameter | Mandatory | Type | Description
--------- | ------- | ----------- | -----------
proposal_id | no | ID | ID of the proposal
template_id | no | ID | ID of the template
title | no | String | Title of the section, shown as the heading on the proposal page. When only `name` is sent, `title` is filled from it
body | no | Text | Body of the section
name | no | String | Internal name of the section, shown in the editor navigation. When only `title` is sent, `name` is filled from it
position | no | Integer | Position in the proposal or template.
reusable | no | Boolean | Default `false`. Reusable sections can be reused to any template / proposal you want.
section_type | no | String | Default `text`. Can be `text` or `cost`. A text section is just a section with a body. A `cost` section can have line items and has a total.
page_break | no | Boolean | Default `false`. PDF page break
optional | no | Boolean | Default `false`. Client can choose the price package when `true`. Price is fixed when `false`
include_total | no | Boolean | Default `false`. Include a subtotal within the section. Not just the end of the proposal.

<aside class="notice">
Filling in the missing <code>title</code> / <code>name</code> only happens on create, so the proposal page and the editor navigation always get a heading. An update only changes the attributes you send — sending only <code>name</code> never rewrites an existing <code>title</code> — and sections created from a reusable section keep that section's own title and name.
</aside>

<aside class="notice">
Creating a section on a template, creating a reusable section, or copying a reusable section (onto a template, or as another reusable section) requires the member's templates or sections permission. A member whose role doesn't allow it receives <code>403 Forbidden</code>. Copying a reusable section onto a proposal the member can read, with <code>reusable</code> set to <code>false</code>, does not require that permission.
</aside>

## Update a section

```shell--curl
curl -X PUT \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H "Authorization: Token token=YOUR_API_KEY" \
  -d '{"section": {"title": "Introduction"}}' \
  "https://app.nusii.com/api/v2/sections/:id"
```

```shell--cli
nusii sections update 100 --title "Introduction"
```

```ruby
require 'nusii-ruby'

Nusii.api_key = 'YOUR_API_KEY'
Nusii.user_agent = 'Your App Name (www.yourapp.com)'

section = Nusii::Section.get(100)
section.title = 'Introduction'
section.save
```

```php
use Nusii\Nusii;

$nusii = new Nusii('YOUR_API_KEY');

$nusii->sections()->update(100, [
    'title' => 'Introduction',
]);
```

```javascript
import { Nusii } from '@nusii/nusii';

const nusii = new Nusii({ apiKey: 'YOUR_API_KEY' });

const section = await nusii.sections.update(100, {
  title: 'Introduction',
});
```

```python
from nusii import Nusii

nusii = Nusii(api_key="YOUR_API_KEY")

section = nusii.sections.update(100, title="Introduction")
```

```go
import "github.com/nusii/nusii-go"

n, err := nusii.New(nusii.WithAPIKey("YOUR_API_KEY"))

section, err := n.Sections.Update(ctx, 100, nusii.SectionParams{
	Title: nusii.String("Introduction"),
})
```

> The above command returns JSON structured like this:

```json
{
  "data": {
    "id": "126",
    "type": "sections",
    "attributes": {
      "currency": "GBP",
      "account_id": 3,
      "proposal_id": 126,
      "template_id": null,
      "title": "Introduction",
      "name": null,
      "body": null,
      "position": 0,
      "reusable": false,
      "section_type": "cost",
      "created_at": "2017-03-03T12:23:37.686Z",
      "updated_at": "2017-03-03T12:23:45.828Z",
      "page_break": false,
      "optional": false,
      "selected": false,
      "include_total": false,
      "total_in_cents": 50000,
      "total_formatted": "£500.00",
      "maximum_total_in_cents": null,
      "maximum_total_formatted": null
    }
  }
}
```

This will return 200 OK and the current JSON representation of the section if the update was a success.

### HTTP Request

`PUT https://app.nusii.com/api/v2/sections/:id`

### Attributes

Parameter | Mandatory | Type | Description
--------- | ------- | ----------- | -----------
proposal_id | no | ID | ID of the proposal. Can't be changed on update. Send the current value or leave it out. A different value returns `422 Unprocessable Entity` with a validation error on `proposal_id`
template_id | no | ID | ID of the template. Can't be changed on update. Send the current value or leave it out. A different value returns `422 Unprocessable Entity` with a validation error on `template_id`
title | no | String | Title of the section
body | no | Text | Body of the section
name | no | String | Internal name of the section
position | no | Integer | Position in the proposal or template.
reusable | no | Boolean | Can't be changed on update, the same as `proposal_id` and `template_id`. Send the current value or leave it out. A different value returns `422 Unprocessable Entity` with a validation error on `reusable`
section_type | no | String | Default `text`. Can be `text` or `cost`. A text section is just a section with a body. A `cost` section can have line items and has a total.
page_break | no | Boolean | Default `false`. PDF page break
optional | no | Boolean | Default `false`. Client can choose the price package when `true`. Price is fixed when `false`
include_total | no | Boolean | Default `false`. Include a subtotal within the section. Not just the end of the proposal.

<aside class="notice">
Updating a section of a template, or a reusable section, requires the member's templates or sections permission. A member whose role doesn't allow it receives <code>403 Forbidden</code>.
</aside>

## Delete a section

```shell--curl
curl -X DELETE \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H "Authorization: Token token=YOUR_API_KEY" \
  "https://app.nusii.com/api/v2/sections/:id"
```

```shell--cli
nusii sections delete 100
```

```ruby
require 'nusii-ruby'

Nusii.api_key = 'YOUR_API_KEY'
Nusii.user_agent = 'Your App Name (www.yourapp.com)'

section = Nusii::Section.get(100)
section.destroy
```

```php
use Nusii\Nusii;

$nusii = new Nusii('YOUR_API_KEY');

$nusii->sections()->delete(100);
```

```javascript
import { Nusii } from '@nusii/nusii';

const nusii = new Nusii({ apiKey: 'YOUR_API_KEY' });

await nusii.sections.delete(100);
```

```python
from nusii import Nusii

nusii = Nusii(api_key="YOUR_API_KEY")

nusii.sections.delete(100)
```

```go
import "github.com/nusii/nusii-go"

n, err := nusii.New(nusii.WithAPIKey("YOUR_API_KEY"))

_, err = n.Sections.Delete(ctx, 100)
```

> The above command returns JSON structured like this:

```json
{
  "data": {
    "id": "164",
    "type": "sections",
    "attributes": {
      "currency": "GBP",
      "account_id": 3,
      "proposal_id": 126,
      "template_id": null,
      "title": "Introduction",
      "name": null,
      "body": null,
      "position": 0,
      "reusable": false,
      "section_type": "cost",
      "created_at": "2017-03-03T12:23:37.686Z",
      "updated_at": "2017-03-03T12:23:45.828Z",
      "page_break": false,
      "optional": false,
      "selected": false,
      "include_total": false,
      "total_in_cents": 50000,
      "total_formatted": "£500.00",
      "maximum_total_in_cents": null,
      "maximum_total_formatted": null
    }
  }
}
```

This endpoint deletes a specific section.

<aside class="notice">
Deleting a section of a template, or a reusable section, requires the member's templates or sections permission. A member whose role doesn't allow it receives <code>403 Forbidden</code>.
</aside>

### HTTP Request

`DELETE https://app.nusii.com/api/v2/sections/:id`
