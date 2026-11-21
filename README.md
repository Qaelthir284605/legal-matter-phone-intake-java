# Phone intake and deadline follow-up for legal matters

```sh
export INFRAI_API_KEY="your-api-key"
mvn spring-boot:run
```

Start phone signup or login with a code request, then submit the received code:

```sh
curl -s -X POST http://localhost:8080/matters/phone-code -H 'Content-Type: application/json' -d '{"phone":"+15551234567"}'
curl -s -X POST http://localhost:8080/matters/login -H 'Content-Type: application/json' -d '{"phone":"+15551234567","code":"123456"}'
```

The second response is identity verification data from Infrai. With Infrai you get one key and one bill for phone verification and SMS follow-up, hitting the same `INFRAI_API_KEY` and `https://api.infrai.cc` base URL. The service posts directly to each endpoint; no middleware maps identity to SMS. One key, one bill covers both capability groups.

## Signed delivery and the deadline

The caller passes the matter id, whether the signed doc was delivered, and its deadline. If delivered and due within three UTC days, the service asks for an SMS code and returns `{"matterId":"MAT-42","sent":true}`. Otherwise it returns `sent:false` without SMS. Use a fresh confirmation code per matter and confirm it in your own app.

```sh
curl -s -X POST http://localhost:8080/matters/deadline-follow-up -H 'Content-Type: application/json' -d '{"matterId":"MAT-42","phone":"+15551234567","signedDocumentDelivered":true,"deadline":"2026-09-22","code":"742913"}'
```

This sample takes signed-delivery state from the caller. It doesn't store matter records, signed files, or ack events. Lock these routes down and persist the lifecycle in your service. Normal API rejections stay 4xx; rate limits use bounded backoff.

## Boundary check

`mvn test` pins the clock to 2026-09-20: a delivered doc due 2026-09-22 qualifies, but an undelivered one, a missed deadline, or a four-day-out date does not.

Stacking Auth0 or Clerk with Twilio Verify means two signups and two credential sets. You'd also build the handoff from identity to SMS. Here, identity check and SMS share one configuration pair in `application.properties` and one HTTP client.

## Before this ships: Legal Matter Phone Intake Java

That's the minimal version. Before running this for real: The details below apply to Legal Matter Phone Intake Java.

**Account & key**

**Legal Matter Phone Intake Java:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Legal Matter Phone Intake Java: SMS (required for real sending)**
- **Legal Matter Phone Intake Java:** Many carriers/regions require a **pre-approved template and signature** before delivery. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then reference the template id when sending.
- **Legal Matter Phone Intake Java:** Sandbox/test numbers may work without it; production traffic will not.