# Motor TW Proposal and Checkout API Payloads

This document captures the FE payload contracts for TW motor proposal and checkout-related APIs in minterprise.

## Wrapper

All POST APIs use the standard minterprise wrapper:

```json
{
  "data": {},
  "meta": {}
}
```

GET APIs use query params and return the standard response wrapper.

---

## 1. POST Proposal / Checkout Save

API:

- `POST /api/minterprise/v2/products/tw/proposals`

Behavior:

- `sendProposal: false` saves or updates checkout data
- `sendProposal: true` submits the proposal to the insurer

### Request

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
    "vehicleDetails": {
      "make": "HONDA",
      "model": "ACTIVA 6G",
      "variant": "STANDARD",
      "fuelType": "PETROL",
      "registrationNumber": "MH12AB1234",
      "rtoCode": "MH12",
      "manufacturingYear": 2021,
      "manufacturingMonth": 6,
      "registrationDate": "20-07-2021",
      "cubicCapacity": 109,
      "exShowroomPrice": 72000,
      "makeModelId": "HONDA_ACTIVA6G_109CC",
      "engineNumber": "JC50E44765432",
      "chassisNumber": "ME4JC502NK4765432",
      "color": "Pearl Nightstar Black",
      "seatingCapacity": 2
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
    "otherDetails": {
      "paymentDetails": {
        "payMode": "ONLINE"
      },
      "insurerSpecificInfo": {
        "hypothecation": false,
        "financierName": null,
        "financierCity": null,
        "isPUCAvailable": true,
        "pucNumber": "PUC1234567",
        "pucExpiryDate": "31-12-2025",
        "inspectionRequired": false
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
        "insurerQuoteId": "BAJAJ-Q-20240510-001",
        "insurerName": "Bajaj Allianz",
        "kycTransactionId": "txn-456",
        "timestamp": "2026-05-19T10:30:00+05:30",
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

### Response When `sendProposal=false`

Echo of the saved checkout data (same shape as request `data`), with server-assigned `proposalId` and `checkoutId` appended:

```json
{
  "data": {
    "quoteId": "QID-TW-1",
    "referenceId": "ATW41N05KP9",
    "premiumResultId": "RID-TW-1",
    "proposalId": "PROP-TW-001",
    "checkoutId": "CHK-TW-001",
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
    "vehicleDetails": {
      "make": "HONDA",
      "model": "ACTIVA 6G",
      "variant": "STANDARD",
      "fuelType": "PETROL",
      "registrationNumber": "MH12AB1234",
      "rtoCode": "MH12",
      "manufacturingYear": 2021,
      "manufacturingMonth": 6,
      "registrationDate": "20-07-2021",
      "cubicCapacity": 109,
      "exShowroomPrice": 72000,
      "makeModelId": "HONDA_ACTIVA6G_109CC",
      "engineNumber": "JC50E44765432",
      "chassisNumber": "ME4JC502NK4765432",
      "color": "Pearl Nightstar Black",
      "seatingCapacity": 2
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
    "otherDetails": {
      "paymentDetails": {
        "payMode": "ONLINE"
      },
      "insurerSpecificInfo": {
        "hypothecation": false,
        "financierName": null,
        "financierCity": null,
        "isPUCAvailable": true,
        "pucNumber": "PUC1234567",
        "pucExpiryDate": "31-12-2025",
        "inspectionRequired": false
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
        "insurerQuoteId": "BAJAJ-Q-20240510-001",
        "insurerName": "Bajaj Allianz",
        "kycTransactionId": "txn-456",
        "timestamp": "2026-05-19T10:30:00+05:30",
        "proposalConsent": true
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

### Response When `sendProposal=true`

Proposal submitted to insurer. Response includes insurer-assigned proposal details:

```json
{
  "data": {
    "quoteId": "QID-TW-1",
    "referenceId": "ATW41N05KP9",
    "premiumResultId": "RID-TW-1",
    "proposalId": "PROP-TW-001",
    "checkoutId": "CHK-TW-001",
    "insurerCode": "BAJAJ",
    "productCode": "tw",
    "sendProposal": true,
    "proposalStatus": "SUCCESS",
    "insurerProposalId": "BAJ-PROP-2026-001",
    "proposalUrl": "https://bajaj-portal.example.com/proposal/BAJ-PROP-2026-001",
    "kycStatus": "VERIFIED",
    "policyTerm": 1,
    "businessType": "RENEWAL",
    "policyType": "COMPREHENSIVE"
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

## 2. GET Checkout

API:

- `GET /api/minterprise/v2/products/tw/checkout?referenceId=ATW41N05KP9`

### Request

GET has no body. FE should send query params:

| Param | Required | Description |
|---|---|---|
| `referenceId` | yes | The quote reference ID |

### Response

Same shape as `POST /proposals` response with `sendProposal=false`.

---

## 3. KYC Checkout Info

API:

- `GET /api/minterprise/v2/products/tw/kyc/checkout-info?insurerCode=BAJAJ&kycType=CKYC`

### Request

GET has no body. FE should send query params:

```json
{
  "insurerCode": "BAJAJ",
  "kycType": "CKYC"
}
```

### Response

```json
{
  "data": [
    {
      "insurerCode": "BAJAJ",
      "kycType": "CKYC",
      "status": true,
      "config": [
        {
          "proposer": {
            "name": "nonEditable",
            "dob": "nonEditable",
            "panNo": "nonEditable"
          },
          "elements": [
            {
              "slide": "PROPOSER",
              "section": "PERSONAL_DETAILS",
              "field": "dob",
              "action": "nonEditable"
            },
            {
              "slide": "PROPOSER",
              "section": "KYC_DETAILS",
              "field": "panNo",
              "action": "nonEditable"
            }
          ]
        }
      ]
    }
  ],
  "meta": {
    "status": "SUCCESS",
    "error": false,
    "traceId": "...",
    "timestamp": "2026-05-19T10:30:00"
  }
}
```

---

## 4. Payment Modes

API:

- `GET /api/minterprise/v2/products/tw/payment-modes?insurerCode=BAJAJ`

### Request

GET has no body. FE should send query params:

```json
{
  "insurerCode": "BAJAJ"
}
```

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
    "timestamp": "2026-05-19T10:30:00"
  }
}
```

---

## 5. Checkout Rules Evaluate

API:

- `POST /api/minterprise/v2/products/tw/checkout/rules/evaluate`

### Request

```json
{
  "data": {
    "facts": {
      "insurerCode": "BAJAJ",
      "policyType": "COMPREHENSIVE",
      "businessType": "RENEWAL",
      "idv": 45000,
      "applicableNcb": 25,
      "hasClaim": false,
      "rtoCode": "MH12",
      "manufacturingYear": 2021,
      "cubicCapacity": 109,
      "payMode": "ONLINE",
      "addOns": ["ZERO_DEP", "PA_OWNER_DRIVER"]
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
    "isValid": true,
    "rules": [],
    "message": "SUCCESS"
  },
  "meta": {
    "status": "SUCCESS",
    "error": false,
    "traceId": "...",
    "timestamp": "2026-05-19T10:30:00"
  }
}
```

---

## 6. `vehicleDetails` — Proposal-time Additional Fields

At proposal time, `vehicleDetails` may include fields beyond what is sent at quote time:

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
