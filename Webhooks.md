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
```

