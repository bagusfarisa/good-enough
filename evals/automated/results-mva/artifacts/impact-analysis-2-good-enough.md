# Return request expiry impact analysis

After launch, an in-scope return request will expire after seven calendar days in **Awaiting customer documents**. The countdown starts when the request enters that status. Product needs to decide whether requests already open on launch day are in scope. Support needs to explain how customers can submit a new request, and Operations needs Product’s decision to know which existing requests may expire.

| Case | Today | After launch | Impact or action |
|---|---|---|---|
| Awaiting customer documents | Stays open until someone closes it. | Expires after seven calendar days in that status. The portal shows **Expired**. The customer can submit a new request, and the expired request stays closed. | Support should explain how to submit a new request. Operations should use the status entry date to determine when an in-scope request will expire. |
| Internal review | Stays open until someone closes it. | Continues without automatic expiry. | Operations continues its usual review process. |
| Completed or cancelled | Records are already closed. | Records are untouched. | No action required. |

**Example.** R-82 was created nine days ago and entered **Awaiting customer documents** two days ago. If it is in scope, it has five calendar days left before expiry.

## Decisions for launch

- **Product** needs to decide whether the expiry rule applies to requests already open on launch day. Operations and Support need that decision to determine whether cases like R-82 are in scope.
- **Communications** needs to decide whether customers receive an expiry email. The portal will show **Expired**.

The source does not specify the portal steps for submitting a new request. Support needs those steps for its customer guidance.
