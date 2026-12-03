# Coffee Mobile Pre-Ordering System

MIS 3371 team project at the University of Houston. I worked with Group 7 on a mobile-friendly app for ordering customized drinks ahead of pickup.

## Problem statement

During rushes, customers wait to order, staff can miss drink customizations, and unscheduled pickups compete for attention. The app gives customers a way to submit an order ahead of time and gives staff a queue for fulfillment.

## Data and implementation

The project used demo orders entered through a web form. Each order record included drink options, pickup time, price, order ID, and status. The HTML, CSS, and JavaScript frontend estimated prices and provided feedback. AWS Amplify hosted the site, API Gateway routed requests to Lambda, and DynamoDB stored accepted orders.

The backend validated menu options and pickup hours, calculated prices, and saved valid orders. The staff portal sorted orders by pickup time and enforced allowed status transitions. Conditional database writes prevented simultaneous updates from overwriting one another.

## Outputs and results

- The final demo showed an iced oat latte order accepted for $6.85 and retrieved by order ID.
- A lookup for an unknown ID returned a 404. The team also covered boundary tests for pickup hours and extra shots.
- The prototype demonstrated order submission, validation, storage, retrieval, and staff fulfillment.

## Limitations

The team evaluated functional behavior in a demo setting. Wait-time reductions were outside the evaluation. The deployment used a shared staff access code, and enforcing pickup slot capacity remained a follow-up task.

**Technical skills** · JavaScript, REST APIs, AWS Lambda, API Gateway, Amplify, DynamoDB, and boundary testing.
