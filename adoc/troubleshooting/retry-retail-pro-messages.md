---
description: Find, correct, and retry a Retail Pro invoice or transfer slip in Job Manager.
---

# Retry a Retail Pro message

Use this guide once Retail Pro invoices and transfer slips for your market appear in Job Manager. You need permission to update and send messages in Job Manager.

HotWax Commerce records the invoice and each inventory transfer slip as separate messages. If an invoice succeeds and a slip fails, you can retry just the slip.

## Find the failed request

1. Open **Job Manager** and go to **Message history**.
2. Set **Direction** to **Outbound**. Under **Message Type**, select **Retail Pro Order to Invoice** or **Retail Pro Transfer Slip**.
3. Search for the System Message ID and open the matching row. In **Message Detail**, confirm the Retail Pro destination and read the latest entry under **Errors**.
4. Check the request under **Message Content**. Use the `OrderNo` to identify an invoice or the `SlipNo` to identify a transfer slip in Retail Pro.

If the last attempt timed out or you can't tell whether Retail Pro accepted it, look up the order or slip in Retail Pro before sending again. If it already exists, ask support to reconcile the records. If you can't find a message for an expected invoice or slip, give support the HotWax order ID.

## Correct and send the request

1. If the error requires a correction to the request, select **Edit Content**. Change only the field you confirmed needs correction. Keep the original `OrderNo` or `SlipNo` and check that the request is valid JSON.
2. Select **Save Content**. Confirm the correction appears under **Message Content** on the same message. Saving updates the request and leaves it ready for a separate send action.
3. Under **Take Control**, select **Send**. If the message is already **Sending**, wait for that attempt to finish. If **Send** is unavailable for a failed message, give support the System Message ID and the latest error.
4. Refresh **Message Detail** and check for **Sent**. In Retail Pro, confirm that the expected invoice or transfer slip appears once. Record the System Message ID and the Retail Pro reference in your support case.

## Practice in a test environment

Use an ADOC test order to practice correcting and sending a failed invoice. Then use a test order whose invoice succeeded and whose slip failed. Retry only the slip and verify that the existing invoice is still the only invoice for the order.
