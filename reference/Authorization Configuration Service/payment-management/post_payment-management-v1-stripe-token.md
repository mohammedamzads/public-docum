---
title: >-
  Get a JWT token for the Percipio organization, user id and a Stripe customer
  ID. Note that expiration will default to 30 seconds if one is not provided. 
  An expiration of <= 0 will throw an error.  Other fields passed will also be
  encoded into the JWT.
api:
  file: auth-config-swagger.json
  operationId: post_payment-management-v1-stripe-token
hidden: false
---