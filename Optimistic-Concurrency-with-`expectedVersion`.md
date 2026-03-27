# Optimistic Concurrency

Some API endpoints that modify resources accept an optional `expectedVersion` field in the request body. This field enables optimistic concurrency control, allowing you to safely perform read-modify-write operations.

## How it works

Every resource in the API has an internal version number — a count of how many changes have been applied to it. When you read a resource, its current version is returned in the response. For example, for matters, the response will include a `matterAggregateVersion` property indicating its current version number.

When you subsequently submit a command to modify that resource, you can pass this version back as `expectedVersion`. The API will verify that no conflicting changes were made to the resource between when you read it and when your command is processed. If another update has occurred that conflicts with yours, your request is rejected rather than silently overwriting the concurrent change.

## Passing `expectedVersion`

```json
{
  "someField": "new value",
  "expectedVersion": 14
}
```

Set `expectedVersion` to the `matterAggregateVersion` value returned from the most recent successful read for that resource.

### Omitting `expectedVersion`

If you omit `expectedVersion` or set it to `0`, no concurrency check is performed and the command is applied unconditionally. Only do this if you are certain that concurrent modifications cannot cause problems.

## Success response

On success the API returns `200 OK` with a `CommandExecutionResult` body:

```json
{
  "aggregates": [
    {
      "aggregateRootId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "currentAggregateVersion": 15,
      "expectedAggregateVersion": 15
    }
  ],
  "builders": []
}
```

Store the new `currentAggregateVersion` and use it as `expectedVersion` on your next command against this resource.

## Conflict responses

When a conflict is detected, the API returns `400 Bad Request` with an `ErrorResponse` body. The `errorCode` field distinguishes conflict failures from other validation errors.

```json
{
  "errorCode": 2,
  "errorCodeName": "Conflict",
  "message": "..."
}
```

There are two distinct conflict scenarios:

| Scenario | Cause | Retryable? |
|---|---|---|
| `errorCode: 2` — conflicting concurrent edits | Another update modified the same resource after your read, and the overlapping changes are incompatible with yours. | Yes — re-fetch the resource to get the latest state and `currentAggregateVersion`, then resubmit. |
| `errorCode: 2` — version ahead of server | The `expectedVersion` you sent is higher than the version the server knows about. | No — this indicates a bug in your client code. Do not retry with the same value. |

> **Note:** A conflict response does not mean your operation can never succeed — it means it cannot succeed *based on the state you observed*. Re-fetch the resource, apply your intended change to the fresh state, and resubmit with the new version.

## Recommended pattern

```
1. GET resource  →  note currentAggregateVersion (e.g. 14)
2. Compute desired changes based on current state
3. PUT/PATCH with expectedVersion: 14
4a. 200 OK  →  store new currentAggregateVersion from response
4b. 400 Conflict  →  go back to step 1 (with exponential backoff)
```

Implement a retry loop with a bounded number of attempts and exponential back-off. Retrying indefinitely is not appropriate — if conflicts persist, investigate whether your integration logic needs to be revised.
