# Motor TW Proposal and Checkout API Payloads

This document captures the FE payload contracts for TW motor proposal and checkout-related APIs in minterprise.
The flow mirrors health exactly — same endpoints, same `sendProposal` flag, no new APIs.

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

The beans currently modeled in minterprise for TW are `TwQuoteRequest`, `TwVehicleDetails`,
`TwPreviousPolicyDetails`, `TwAddonSelection`, `TwIntegrationPremiumRequest`, `TwIntegrationRequestScope`,
and `TwQuotationResult`. A dedicated `TwProposalRequest` bean does not yet exist — the proposal flow will
use the shared `ProposalRequest` base class with motor-specific fields carried in `otherDetails`, the same
way health carries `HealthOtherDetails`.

The following fields from the legacy motor-service-v2 `MotorCheckoutDto` are **out of scope for phase 1**
and are not yet part of the minterprise TW contract:

`middleName`, `alternateMobile`, `aadhaarNumber`, `gstin`, `panNotAvailable`, `uploadedFormType`,
`isCorrespondingAddressSameAsRegisteredAddress`, `isIndividual`, `organizationName`, `tpInsurerCode`,
`tpPolicyNumber`, `financierId`, `userSelectedPaymentMode`, `inspectionDetails`, `tpStartDt`,
`paOwnerDriver`, `pucDeclaration`, `isInspectionRaised`

These will be added when the TW proposal bean is fully modeled.

---

## APIs

- `POST /api/minterprise/v2/products/tw/proposals`
- `PUT /api/minterprise/v2/products/tw/proposals`
- `GET /api/minterprise/v2/products/tw/proposals?referenceId=...`
- `GET /api/minterprise/v2/products/tw/paymentmodes?planId=...&insurer=...`
- `POST /api/minterprise/v2/products/tw/rules/evaluate`

---

## 1. POST Proposal / Checkout Save or Submit

API:

- `POST /api/minterprise/v2/products/tw/proposals`

Behavior:

- `sendProposal: false` — saves or updates checkout data (no IH call)
- `sendProposal: true` — submits the proposal to the insurer via IH

### Request

```json
{
  "data": {
    "quoteId": "QID-TW-1",
    "referenceId": "ATW41N05KP9",
    "premiumResultId": "RID-TW-1",
    "insurerCode": "BAJAJ",
    "productCode": "tw",
    "insurerQuoteId": "BAJAJ-Q-20240510-001",
    "internalProductCode": "bajaj-tw-comprehensive",
    "productId": "bajaj-comprehensive",
    "sendProposal": false,
    "initiateKycFlag": false,
    "leadName": "Rahul Sharma",
    "businessType": "RENEWAL",
    "policyType": "COMPREHENSIVE",
    "policyTerm": 1,
    "tenant": "ippb",
    "broker": "ippb",
    "partnerId": "647f458828effa0001044980",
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
      "paymentDetails": {
        "payMode": "ONLINE"
      },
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
      "checkoutInfo": {
        "stage": "INITIAL",
        "status": "INITIATED",
        "motorSpecificData": {
          "policyType": "COMPREHENSIVE",
          "businessType": "RENEWAL",
          "idv": 45000,
          "applicableNcb": 25,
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
          }
        },
        "insurerName": "Bajaj Allianz",
        "kycTransactionId": "txn-456",
        "timestamp": "2026-05-19T10:30:00+05:30",
        "isRepremiumCallCompleted": false,
        "proposalConsent": true
      }
    }
  },
  "meta": {
    "status": "SUCCESS",
    "error": false
  }
}
```

### Response when `sendProposal: false`

Echo of the saved proposal data (same shape as request `data`):

```json
{
  "data": {
    "quoteId": "QID-TW-1",
    "referenceId": "ATW41N05KP9",
    "premiumResultId": "RID-TW-1",
    "insurerCode": "BAJAJ",
    "productCode": "tw",
    "sendProposal": false,
    "leadName": "Rahul Sharma",
    "businessType": "RENEWAL",
    "policyType": "COMPREHENSIVE",
    "policyTerm": 1,
    "tenant": "ippb",
    "broker": "ippb",
    "partnerId": "647f458828effa0001044980",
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
      "paymentDetails": {
        "payMode": "ONLINE"
      },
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
      "checkoutInfo": {
        "stage": "INITIAL",
        "status": "INITIATED",
        "motorSpecificData": {
          "policyType": "COMPREHENSIVE",
          "businessType": "RENEWAL",
          "idv": 45000,
          "applicableNcb": 25,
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
          }
        },
        "insurerName": "Bajaj Allianz",
        "kycTransactionId": "txn-456",
        "timestamp": "2026-05-19T10:30:00+05:30",
        "isRepremiumCallCompleted": false,
        "proposalConsent": true
      }
    }
  },
  "meta": {
    "status": "SUCCESS",
    "error": false
  }
}
```

### Response when `sendProposal: true`

Proposal submitted to insurer. Response includes insurer-assigned IDs and any KYC redirect:

```json
{
  "data": {
    "quoteId": "QID-TW-1",
    "referenceId": "ATW41N05KP9",
    "premiumResultId": "RID-TW-1",
    "insurerCode": "BAJAJ",
    "productCode": "tw",
    "sendProposal": true,
    "proposalStatus": "SUCCESS",
    "insurerProposalId": "BAJ-PROP-2026-001",
    "proposalUrl": "https://bajaj-portal.example.com/proposal/BAJ-PROP-2026-001",
    "kycRequired": false,
    "kycStatus": "VERIFIED",
    "policyType": "COMPREHENSIVE",
    "businessType": "RENEWAL",
    "policyTerm": 1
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

Used for incremental updates after the initial save — KYC completion, IDV re-selection, incremental field saves. Same shape as POST; include `referenceId`, `productCode`, and only the fields being updated.

### Request (KYC completion example)

```json
{
  "data": {
    "referenceId": "ATW41N05KP9",
    "productCode": "tw",
    "insurerCode": "BAJAJ",
    "kycObject": {
      "applicationId": "APP-001",
      "kycId": "KYC-001",
      "ckycNumber": "12345678901234",
      "iskycVerified": true
    },
    "otherDetails": {
      "checkoutInfo": {
        "kycTransactionId": "APP-001",
        "isRepremiumCallCompleted": true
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

Same shape as POST response, reflecting updated state.

---

## 3. GET Proposal — Fetch

API:

- `GET /api/minterprise/v2/products/tw/proposals?referenceId=ATW41N05KP9`

| Param | Required | Notes |
|---|---|---|
| `referenceId` | yes | The quote/proposal reference ID |

### Response

Same shape as `POST /proposals` response with `sendProposal: false`, reflecting current persisted state.

---

## 4. GET Payment Modes

API:

- `GET /api/minterprise/v2/products/tw/paymentmodes?planId=bajaj-comprehensive&insurer=BAJAJ`

Note: path is `/paymentmodes` (no hyphen). Both `planId` and `insurer` are required — server returns an
error if either is blank.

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

## 5. POST Rules Evaluate

API:

- `POST /api/minterprise/v2/products/tw/rules/evaluate`

Note: body is a **raw JSON object** (not wrapped in `{ "data": ... }`). The `x-broker` header is used
server-side to resolve broker-specific rules.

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

## 6. Proposal-time `vehicleDetails` additional fields

> **Phase 1 note:** The fields below (`engineNumber`, `chassisNumber`, `color`, `seatingCapacity`,
> `hypothecation`, `financierName`, `financierCity`, PUC fields) are **not yet modeled** in
> `TwVehicleDetails`. They will be added to the bean before proposal submission is enabled. Until then,
> FE should send them inside `otherDetails.vehicleDetails` as pass-through.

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
