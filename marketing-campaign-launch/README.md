# Marketing Campaign Launch Control

**Industry:** Marketing operations  
**Implementation:** One Make scenario (27 modules)

## Business problem

Campaigns slip or launch without complete approvals when asset and launch readiness are tracked in separate places.

## How it works

Read the campaign register and route rows through readiness and exception checks. Use Sheets updates and controlled email notifications to make ownership and next steps explicit.

## What was tested

Spreadsheet and routing checks were reported; end-to-end Make execution not verified for this portfolio.

## Blueprint / source

A [sanitized native Make blueprint](blueprint.json) preserves the module graph and logic where safe to share. Account connections and private settings were removed; placeholders replace the original resource IDs and inboxes. Import into a **new** sandbox scenario, reconnect your own test accounts and sheets, review all mappings and leave scheduling off until validated. The sanitized file was checked as JSON and compared to the original module graph; it has not been re-imported or run.
