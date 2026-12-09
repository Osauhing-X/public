# Verify a customer workflow end to end

A customer clicks “Send enquiry”. The website shows a checkmark, but nothing appears in the office queue. Was the enquiry saved? Did the confirmation email go out? Test these separately. A friendly confirmation screen proves neither.

## Example: a maintenance enquiry from website to office

1. The **application** takes contact details and a description of the job. Show “Enquiry received” only after the record is saved. Give the customer a reference that can be used to find the same enquiry later.
2. A **module** stores the enquiry and displays it in the staff queue. Use the installed instance that is bound to this application. Customers should not see internal notes or other people’s enquiries.
3. An **integration** can send a notification when the provider and action are configured. Verify this separately at the provider. A failed email must not make the system forget or recreate an enquiry it has already saved.
4. A **staff member** picks up the enquiry and contacts the customer. Receipt, approval and payment are separate events.

This is an example to build, not a workflow included in Core out of the box. Choose compatible packages or build what is missing. [Connect the packages](/en/docs/connect-packages) so each instance can perform only the actions it needs. A background **service** or scheduled job might check the queue regularly; it should not be the only evidence that the form saved. An **add-on** extends Core’s platform features and is not where enquiries are stored.

## Run one test you can trace

Open the application in a private window and submit test data only, labelled `TEST-001` for example. Open the staff module in a separate session. Find the same reference, compare fields and refresh both views. Check email in a test mailbox or the provider’s logs. A provider accepting the send does not necessarily mean it reached the customer’s inbox.

| Try this | Expected result |
| --- | --- |
| Leave a required field blank. | The form explains the error, keeps other entries and creates no invalid staff record. |
| Double-click, or retry the same submission after a connection loss. | One action does not produce two records or confirmations. If the browser cannot determine the outcome, check the original reference or job before trying again. |
| Disable the notification connection in a test instance. | The saved enquiry remains visible to staff; sending failure is shown separately. |
| Switch test customer accounts or open a second test record’s address. | The application does not expose the other customer’s details. |
| Test before and after a package update. | The old record still opens and the new test is saved to the intended instance. |

If payments are added later, use the provider’s test environment. A redirect in the browser is not proof of payment. Mark an order paid only after a verified server-side provider confirmation, such as a signed payment event or a checked status request. Match the order reference, amount and currency, and ensure repeated events do not create another entry.

## If the result does not match

Start from the same test reference. Check whether the application received it, whether the intended module stored it, and only then whether the external action completed. The application’s **Logs** tab, **Work → Jobs** for background work, and the provider’s own logs answer different questions. Do not put credentials or the full customer form in logs. If only the notification failed, fix that step rather than resubmitting the whole enquiry.

See also [Publish the website](/en/docs/landing-page) and [Configure an integration](/en/docs/integrations-guide).
