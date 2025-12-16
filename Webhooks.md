Xakia provides integrators with a number of webhooks invoked from specific events within the system. Currently these consist of the following events:
* Matter Created
* Matter Updated
* Matter Deleted
* Matter Status Changed

_Note: Additional webhooks can be provided upon request._

## Managing Webhooks
To manage webhooks in Xakia, navigate to Admin -> Developers -> Webhooks tab

### Create a Webhook
* Select the new button
* Enter a webhook name
* Enter a callback url (POST)
* Select the events to trigger the webhook
* Take note of the the Secret
* Click Save

### Payload
When a webhook is invoked in Xakia, the following payload will be posted to the callback URL. To secure the webhook, a validation signature is included in the request header as `x-xa-signature` with the value from the secret as configured in admin. Any requests received should validate the secrets and discard any when they do not match.

```csharp
public class WebhookPayload<T> where T : IWebhookPayloadData
{
     /// <summary>
     /// The Id the the Webhook source – usually Matter Id
     /// </summary>
     public Guid Id { get; set; }

     /// <summary>
     /// The event being triggered
     /// </summary>
     public string Event { get; set; }

     /// <summary>
     /// The DateTime the event was triggered
     /// </summary>
     public DateTime CreatedUtc { get; set; }

     /// <summary>
     /// Payload version number
     /// </summary>
     public string Version { get; set; } = "1.0";

     /// <summary>
     /// The Webhook data
     /// </summary>
     public T Data { get; set; }
}


public class MatterPayload : IWebhookPayloadData
{
    /// <summary>
    /// The matter number
    /// </summary>
    public int Number { get; set; }

    /// <summary>
    /// The Matter name
    /// </summary>
    public string Name { get; set; }

    /// <summary>
    /// The Matter manager
    /// </summary>
    public Guid ManagerId { get; set; }

    /// <summary>
    /// The current status
    /// </summary>
    public string Status { get; set; }

    /// <summary>
    /// The Group assigned to the matter
    /// </summary>
    public FieldData Group { get; set; }

    /// <summary>
    /// The matter Division
    /// </summary>
    public FieldData Division { get; set; }

    /// <summary>
    /// The matter category
    /// </summary>
    public FieldData Category { get; set; }

    /// <summary>
    /// Date the Matter was created
    /// </summary>
    public DateTime DateCreated { get; set; }

    /// <summary>
    /// Date the Matter was recieved
    /// </summary>
    public DateTime DateReceived { get; set; }
    
    /// <summary>
    /// Date the Matter is required
    /// </summary>
    public DateTime DateRequired { get; set; }

    /// <summary>
    /// The matter description
    /// </summary>
    public string Description { get; set; }
}

public enum MatterStatusType
{
    Draft = -2,
    Pending = -1,
    NotStarted = 0,
    InProgress = 1,
    AwaitingAction = 2,
    Completed = 3,
    Cancelled = 4,
    Rejected = 5
}
```
#### Example Payload
```
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "event": "Matter.Created",
  "createdUtc": "2025-12-16T14:30:00Z",
  "version": "1.0",
  "data": {
    "number": 12345,
    "name": "Corporate Merger - Acme Inc.",
    "managerId": "a1b2c3d4-5e6f-7g8h-9i0j-k1l2m3n4o5p6",
    "status": "0",
    "group": {
      "id": "7f8e9d0c-1b2a-3c4d-5e6f-7g8h9i0j1k2l",
      "value": "Corporate Law"
    },
    "division": {
      "id": "8a9b0c1d-2e3f-4g5h-6i7j-8k9l0m1n2o3p",
      "value": "Commercial Division"
    },
    "category": {
      "id": "9b0c1d2e-3f4g-5h6i-7j8k-9l0m1n2o3p4q",
      "value": "Mergers & Acquisitions"
    },
    "dateCreated": "2025-12-16T14:30:00Z",
    "dateReceived": "2025-12-15T14:30:00Z",
    "dateRequired": "2026-03-15T14:30:00Z",
    "description": "Handle all legal aspects of the merger between Client Corp and Acme Inc."
  }
}
```
