# Order Validation Service

## Service Name

WmOrderManagement.order:validateOrder

## Purpose

Validate incoming customer orders before
sending them to SAP.

## Validation Rules

- Order ID is mandatory.
- Customer ID is mandatory.
- Order amount must be greater than zero.
- Currency is mandatory.

## Error Handling

Return a validation error when mandatory
fields are missing.
