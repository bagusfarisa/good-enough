# Return request expiry — launch impact analysis

After launch, in-scope return requests expire after seven calendar days in **Awaiting customer documents**. The seven days start when the request enters that status. Customers will see **Expired** in the portal and can submit a new request. The expired request stays closed.

Product still needs to decide whether the rule applies to requests already open on launch day. That decision determines whether those requests can expire under the new rule.

## What changes

| Case | Today | After launch | Launch action |
|---|---|---|---|
| Awaiting customer documents | Stays open indefinitely unless someone closes it. | Expires after seven calendar days in the status if in scope. | Operations should use the date the request entered the status to determine time remaining. |
| Expired request | Requests do not expire automatically. | The portal shows **Expired**. The customer can submit a new request. The expired request stays closed. | Support should explain how to submit a new request. |
| Internal review | Stays open indefinitely unless someone closes it. | The expiry rule leaves these requests open. | — |
| Completed or cancelled | The record is already closed. | Records are untouched. | — |

## Decisions for the launch discussion

- **Product** needs to decide whether the rule covers requests already open on launch day. Operations and Support need that decision to determine which existing requests can expire.
- **Communications** needs to decide whether to send an expiry email. Support can confirm that customers will see **Expired** in the portal. Email notification is pending.

**Example.** R-82 was created nine days ago and entered **Awaiting customer documents** two days ago. If it is in scope, it has five calendar days left in that status.
