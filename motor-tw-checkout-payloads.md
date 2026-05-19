# Motor TW Proposal and Checkout API Payloads

This document captures the FE payload contracts for TW motor proposal and checkout-related APIs in minterprise.

## Wrapper

All POST and PUT APIs use the standard minterprise wrapper:

```json
{
  "data": {},
  "meta": {}
}
```

GET APIs use query params and return the standard response wrapper.

---

## Phase 1 scope note

The beans currently modeled in minterprise for TW are `TwQuoteRequest`, `TwVehicleDetails`, `TwPreviousPolicyDetails`, `TwAddonSelection`, `TwIntegrationPremiumRequest`, `TwIntegrationRequestScope`, and `TwQuotationResult`. A dedicated `TwProposalRequest` bean does not yet exist — the proposal flow will use the shared `ProposalRequest` base class (same as health/life), with motor-specific fields carried in `otherDetails`.

The following fields from the legacy motor-service-v2 `MotorCheckoutDto` are **out of scope for phase 1** and are not yet part of the minterprise TW contract:

`middleName`, `alternateMobile`, `aadhaarNumber`, `gstin`, `panNotAvailable`, `uploadedFormType`, `isCorrespondingAddressSameAsRegisteredAddress`, `isIndividual`, `organizationName`, `tpInsurerCode`, `tpPolicyNumber`, `financierId`, `userSelectedPaymentMode`, `inspectionDetails`, `tpStartDt`, `paOwnerDriver`, `pucDeclaration`, `isInspectionRaised`

These will be added in a future phase when the TW proposal bean is fully modeled.

---

## Proposal lifecycle

| Step | API | Purpose |
|---|---|---|
| 1 | `POST /products/tw/proposals` | Create proposal — save customer/vehicle data, trigger KYC |
| 2 | `PUT /products/tw/proposals` | Update proposal — KYC result, re-premium, incremental saves |
| 3 | `GET /products/tw/proposals?referenceId=...` | Fetch current proposal state |
| 4 | `POST /products/tw/checkout` | Final submission — send proposal to insurer |

There is no `sendProposal` flag. The create/save step and the final submission step are two separate endpoints.

---

## 1. POST Proposal — Create

API:

- `POST /api/minterprise/v2/products/tw/proposals`

Creates the proposal record and initiates KYC if required.

### Request

```json
{
  "data": {
    "quoteId": "QID-TW-1",
    "referenceId": "ATW41N05KP9",
    "premiumResultId": "RID-TW-1",
    "insurerCode": "BAJAJ",
    "productCode": "tw",
    "leadName": "Rahul Sharma",
    "businessType": "RENEWAL",
    "policyType": "COMPREHENSIVE",
    "policyTerm": 1,
    "personalDetails": {
      "title": "MR",
      "firstName": "Rahul",
      "lastName": "Sharma",
      "dob": "1990-05-15T00:00:00+05:30",
      "gender": "MALE",
      "mobile": "9876543210",
      "email": "rahul.sharma@example.com",
      "pan": "ABCDE1234F",
      "maritalStatus": "Married",
      "occupation": "Salaried",
      "age": 35,
      "pincode": "411041"
    },
    "registeredAddress": {
      "address1": "Flat 301, Sunrise Apartments",
      "address2": "Baner Road",
      "city": "Pune",
      "state": "Maharashtra",
      "pincode": "411041",
      "country": "India"
    },
    "communicationAddress": {
      "address1": "Flat 301, Sunrise Apartments",
      "address2": "Baner Road",
      "city": "Pune",
      "state": "Maharashtra",
      "pincode": "411041",
      "country": "India"
    },
    "nomineeDetails": [
      {
        "title": "MRS",
        "firstName": "Sunita",
        "lastName": "Sharma",
        "dob": "1993-08-22T00:00:00+05:30",
        "relationship": "Spouse",
        "gender": "F",
        "mobile": "9876543211"
      }
    ],
    "otherDetails": {
      "vehicleDetails": {
        "make": "HONDA",
        "model": "ACTIVA 6G",
        "variant": "STANDARD",
        "fuelType": "PETROL",
        "registrationNumber": "MH12AB1234",
        "rtoCode": "MH12",
        "manufacturingYear": "2021",
        "manufacturingMonth": 6,
        "registrationDate": "20-07-2021",
        "cubicCapacity": "109",
        "exShowroomPrice": 72000,
        "makeModelId": "HONDA_ACTIVA6G_109CC"
      },
      "previousPolicyDetails": {
        "previousInsurer": "BAJAJ",
        "previousPolicyNumber": "OG-23-1234-1821-00000001",
        "previousPolicyType": "COMPREHENSIVE",
        "odExpiryDate": "19-07-2025",
        "tpExpiryDate": "19-07-2025",
        "hasClaim": false,
        "previousNcb": 20,
        "isActualExpiryDate": true,
        "isTpExpiryDateSet": true
      },
      "paymentDetails": {
        "payMode": "ONLINE"
      },
      "premiumDetails": {
        "idv": 45000,
        "basicOdPremium": 1260,
        "odPremium": 1512,
        "tpPremium": 714,
        "addOnPremium": 560,
        "ncbDiscount": 315,
        "netPremium": 2471,
        "taxAmount": 445,
        "totalPremium": 2916,
        "applicableNcb": 25
      },
      "addOns": {
        "ZERO_DEP": {
          "code": "ZERO_DEP",
          "selected": true,
          "premium": 374
        },
        "PA_OWNER_DRIVER": {
          "code": "PA_OWNER_DRIVER",
          "selected": true,
          "premium": 186
        }
      },
      "insurerQuoteId": "BAJAJ-Q-20240510-001"
    }
  },
  "meta": {
    "status": "SUCCESS",
    "error": false
  }
}
```

### Response

```json
{
  "data": {
    "quoteId": "QID-TW-1",
    "referenceId": "ATW41N05KP9",
    "premiumResultId": "RID-TW-1",
    "proposalId": "PROP-TW-001",
    "insurerCode": "BAJAJ",
    "productCode": "tw",
    "leadName": "Rahul Sharma",
    "businessType": "RENEWAL",
    "policyType": "COMPREHENSIVE",
    "proposalStatus": "INITIATED",
    "kycStatus": "PENDING"
  },
  "meta": {
    "status": "SUCCESS",
    "error": false,
    "traceId": "...",
    "timestamp": "..."
  }
}
```

---

## 2. PUT Proposal — Update

API:

- `PUT /api/minterprise/v2/products/tw/proposals`

Used for incremental updates — KYC completion, re-premium after IDV change, or updating any field before final checkout. Same request shape as POST; only changed fields need to be sent (plus `referenceId`).

### Request (KYC completion example)

```json
{
  "data": {
    "referenceId": "ATW41N05KP9",
    "productCode": "tw",
    "insurerCode": "BAJAJ",
    "otherDetails": {
      "kycDetails": {
        "kycId": "KYC-001",
        "applicationId": "APP-001",
        "ckycNumber": "12345678901234",
        "iskycVerified": true,
        "kycType": "CKYC",
        "kycStatus": "VERIFIED"
      }
    }
  },
  "meta": {
    "status": "SUCCESS",
    "error": false
  }
}
```

### Response

Same shape as POST response with updated `kycStatus` and `proposalStatus`.

---

## 3. GET Proposal — Fetch

API:

- `GET /api/minterprise/v2/products/tw/proposals?referenceId=ATW41N05KP9`

| Param | Required | Notes |
|---|---|---|
| `referenceId` | yes | The quote/proposal reference ID |

### Response

Same shape as POST /proposals response, reflecting current persisted state.

---

## 4. POST Checkout — Final Submit

API:

- `POST /api/minterprise/v2/products/tw/checkout`

Submits the proposal to the insurer. Called after KYC is complete and all proposal data is confirmed. Same request shape as POST /proposals — send the full final payload.

### Request

Same shape as `POST /proposals` request (full proposal data).

### Response

```json
{
  "data": {
    "referenceId": "ATW41N05KP9",
    "proposalId": "PROP-TW-001",
    "insurerCode": "BAJAJ",
    "productCode": "tw",
    "proposalStatus": "SUCCESS",
    "insurerProposalId": "BAJ-PROP-2026-001",
    "proposalUrl": "https://bajaj-portal.example.com/proposal/BAJ-PROP-2026-001",
    "kycStatus": "VERIFIED",
    "policyType": "COMPREHENSIVE",
    "businessType": "RENEWAL"
  },
  "meta": {
    "status": "SUCCESS",
    "error": false,
    "traceId": "...",
    "timestamp": "..."
  }
}
```

---

## 5. GET Payment Modes

API:

- `GET /api/minterprise/v2/products/tw/paymentmodes?planId=bajaj-comprehensive&insurer=BAJAJ`

Note: path is `/paymentmodes` (no hyphen). Both params are required — the server returns an error if either is blank.

| Param | Required | Notes |
|---|---|---|
| `planId` | yes | Plan/product ID from the quote response |
| `insurer` | yes | Insurer code, e.g. `BAJAJ`, `ICICI`, `HDFC` |

### Response

```json
{
  "data": {
    "paymentModes": {
      "ONLINE": {
        "enabled": true,
        "displayName": "Online"
      },
      "CHEQUE": {
        "enabled": false,
        "displayName": "Cheque"
      }
    }
  },
  "meta": {
    "status": "SUCCESS",
    "error": false,
    "traceId": "...",
    "timestamp": "..."
  }
}
```

---

## 6. POST Rules Evaluate

API:

- `POST /api/minterprise/v2/products/tw/rules/evaluate`

Note: path is `/rules/evaluate` — there is no `/checkout/rules/evaluate` path. The request body is a **raw JSON object** (not wrapped in `{ "data": ... }`). The `x-broker` header is read server-side.

### Request

```json
{
  "insurerCode": "BAJAJ",
  "policyType": "COMPREHENSIVE",
  "businessType": "RENEWAL",
  "idv": 45000,
  "applicableNcb": 25,
  "hasClaim": false,
  "rtoCode": "MH12",
  "manufacturingYear": "2021",
  "cubicCapacity": "109",
  "payMode": "ONLINE",
  "addOns": ["ZERO_DEP", "PA_OWNER_DRIVER"]
}
```

### Response

```json
{
  "data": {
    "isValid": true,
    "rules": [],
    "message": "SUCCESS"
  },
  "meta": {
    "status": "SUCCESS",
    "error": false,
    "traceId": "...",
    "timestamp": "..."
  }
}
```

---

## 7. Proposal-time `vehicleDetails` additional fields

> **Phase 1 note:** The fields below (`engineNumber`, `chassisNumber`, `color`, `seatingCapacity`, `hypothecation`, `financierName`, `financierCity`, PUC fields) are **not yet modeled** in `TwVehicleDetails`. They will be added to the bean before proposal submission is enabled. FE should send them inside `otherDetails` as free-form fields until the bean is extended.

| Field | Type | Notes |
|---|---|---|
| `engineNumber` | string | Mandatory for proposal submission |
| `chassisNumber` | string | Mandatory for proposal submission |
| `color` | string | Vehicle colour |
| `seatingCapacity` | number | Usually 2 for TW |
| `hypothecation` | boolean | `true` if loan-financed |
| `financierName` | string | Financier bank/NBFC name if hypothecated |
| `financierCity` | string | Financier branch city if hypothecated |
| `isPUCAvailable` | boolean | PUC certificate available |
| `pucNumber` | string | PUC certificate number |
| `pucExpiryDate` | string | PUC expiry `DD-MM-YYYY` |
| `inspectionRequired` | boolean | Set by insurer based on vehicle age / break-in |
