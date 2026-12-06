# Logistics Delivery Control

**Industry:** Logistics & distribution  
**Implementation:** One Make scenario (44 modules)

## Business problem

Exceptions that sit in a delivery tracker without an owner can become missed commitments. The scenario turns delivery state into an owner action and records the closure.

## How it works

Read the delivery register and operating settings; evaluate routing rules; update status and the action log; send route-specific alerts to a controlled inbox. Closure and repeat-run behavior are part of the design.

## What was tested

Original Make demo: six routes exercised, 12 messages to the demo inbox, no duplicate sends on rerun, and closure verified.

## Blueprint / source

A [sanitized native Make blueprint](blueprint.json) preserves the module graph and logic where safe to share. Account connections and private settings were removed; placeholders replace the original resource IDs and inboxes. Import into a **new** sandbox scenario, reconnect your own test accounts and sheets, review all mappings and leave scheduling off until validated. The sanitized file was checked as JSON and compared to the original module graph; it has not been re-imported or run.
