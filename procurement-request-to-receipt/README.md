# Procurement Request-to-Receipt Control

**Industry:** Procurement  
**Implementation:** One Make scenario (27 modules)

## Business problem

Buyers need visibility between the purchase request and receipt, especially when an exception falls between approval, ordering and goods-in.

## How it works

Read the request register; route eligible rows into approval or follow-up actions; update the register and send controlled alerts. Keep exception handling and duplicate suppression inside the same scenario.

## What was tested

Original build report records four tested branches plus validation and deduplication.

## Blueprint / source

A [sanitized native Make blueprint](blueprint.json) preserves the module graph and logic where safe to share. Account connections and private settings were removed; placeholders replace the original resource IDs and inboxes. Import into a **new** sandbox scenario, reconnect your own test accounts and sheets, review all mappings and leave scheduling off until validated. The sanitized file was checked as JSON and compared to the original module graph; it has not been re-imported or run.
