# Incident: YYYY-MM-DD HH-mm-ss

## Summary

From 18:58:32 UTC to 19:15:58 UTC on Nov. 28, 2026, all users were unable to order pizzas, encountering 500 status code errors. This was triggered by an update in the pizza factory at 15:00:00 UTC on Nov. 28, 2026. The update was meant to allow for chaos testing of the pizza factory, allowing errors to be caught before being deployed to production.

A bug in this code caused no more pizzas to be produced by the production version of the factory, leading to our customers being unable to order nonexistent pizzas. This event was detected by Grafana metrics, and the team started working on this event by identifying the sources of the 500 errors, reproducing those calls to the jwt-pizza-service, and reversing the change in the pizza factory. This critical incident affected 100% of users.

## Detection

This incident was detected when the JWT Pizza DevOps team checked the Grafana dashboard after running a traffic script and encountering errors with ordering, and Denise Braithwaite was paged to resolve the incident.

While an alert had been set up beforehand for detecting the latency of pizza orders and the rate of errors, their thresholds were too high to detect the incident (5000 ms and 6 errors) as they were based on extreme cases resulting from a traffic script. As such, a decrease in the threshold of the pizza order latency alert and the introduction of an alert for increased pizza failures will be set up by Denise Braithwaite so that these incidents can be caught and addressed much sooner.

## Impact

For 17 minutes between 11:58:32 UTC and 12:15:58 UTC on 11/28/26, our users experienced this incident. 

This incident affected 2 customers (50% of JWT Pizza users), who experienced an inability to order a pizza, encountering 500 status code errors.

No support tickets/social media posts were submitted.

## Timeline

All times are UTC.

- _6:15_ - Update to pizza factory for chaos testing requested.
- _15:00_ - Chaos testing update completed and deployed to production.
- _18:58_ - Inability to order pizzas begins occurring.
- _19:11_ - JWT Pizza DevOps team is made aware of errors
- _19:12_ - Error logs begin being reproduced
- _19:15_ - JWT Pizza DevOps team report pizza factory bug to JWT Pizza Factory team
- _19:16_ - JWT Pizza Factory code is reverted to previous build in production
- _19:20_ - Jwt Pizza DevOps team and JWT Pizza Factory team confirm JWT Pizza and JWT Pizza Factory to be stable respectively, and customer impact resolved.

## Response

After encountering errors with a traffic script at 19:11 UTC, Denise Braithwaite came online at 19:12 UTC  in Grafana. The thresholds of alerts were not configured properly, leading to a 13 minute delay from the time of the incident first occurring to Denise's response.

## Root cause

A bug in the pizza factory lead to chaos testing being enacted in the production environment instead of a testing environment.

## Resolution

By reverting the production code of the pizza factory to its previous state before the chaos testing update, service and functionality were able to be restored as confirmed by use of the traffic script and monitoring of Grafana logs and metrics. 

## Prevention

This is the first incident with this root cause.

## Action items

1. Tests to ensure chaos testing endpoints are not ported to production environment - JWT Pizza Factory Team
2. Update pizza order latency alert threshold to reduce time-to-detection - JWT Pizza DevOps Team
3. Create pizza failure alert to identify uptick in pizza factory failures - JWT Pizza DevOps Team
