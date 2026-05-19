# Motor TW Quote FE Spec (Exact Payloads Only)

This document captures the FE payload contracts for the Two-Wheeler motor quote APIs in minterprise.
`pospUserName` must be sent at flat `data.premiumRequest.pospUserName`.
`businessType` must be sent inside `data.premiumRequest.vehicleDetails.businessType` or at `data.premiumRequest.businessType`.
`policyType` must be sent inside `data.premiumRequest.policyType` (COMPREHENSIVE / TP / OD / SAOD).

APIs:
- `POST /api/minterprise/v2/products/tw/quotes`
- `GET /api/minterprise/v2/products/tw/quotes?referenceId=...&includeRequest=true|false&filterValue=...`
- `GET /api/minterprise/v2/products/tw/quotes/poll?referenceId=...&uniqueId=...&keyList=...`

---

## Business Type Reference

| `businessType` | Meaning |
|---|---|
| `NEW` | Brand new vehicle, first-time insurance |
| `RENEWAL` | Policy renewal with the **same insurer** |
| `ROLLOVER` | Policy renewal switching to a **different insurer** |

For `RENEWAL` and `ROLLOVER`, `previousPolicyDetails` is required.

---

## 1) Request Payloads (exact)

### 1.1 New Business — Comprehensive

First-time insurance for a new vehicle. No `previousPolicyDetails` needed.

```json
{
  "data": {
    "premiumRequest": {
      "pospUserName": "66bb2378ae016500016e5a06",
      "personalDetails": {
        "customerName": "Rahul Sharma",
        "userMobile": "9876543210",
        "userEmail": "rahul.sharma@example.com",
        "customerId": "CUST001"
      },
      "businessType": "NEW",
      "policyType": "COMPREHENSIVE",
      "vehicleDetails": {
        "make": "HONDA",
        "model": "ACTIVA 6G",
        "variant": "STANDARD",
        "fuelType": "PETROL",
        "registrationNumber": "NEW",
        "rtoCode": "MH12",
        "manufacturingYear": "2024",
        "manufacturingMonth": 3,
        "registrationDate": "15-04-2024",
        "cubicCapacity": "109",
        "exShowroomPrice": 75000,
        "makeModelId": "HONDA_ACTIVA6G_109CC"
      },
      "idv": 0,
      "applicableNcb": 0,
      "addOns": [
        {
          "code": "ZERO_DEP",
          "selected": true
        },
        {
          "code": "RSA",
          "selected": true
        },
        {
          "code": "PA_OWNER_DRIVER",
          "selected": true
        }
      ],
      "partnerTracksLead": true,
      "saveCompleteRequest": true,
      "vertical": "TW"
    }
  }
}
```

---

### 1.2 Renewal — Same Insurer (RENEWAL)

Policy renewal where the customer stays with the same insurer. `previousInsurer` matches the target insurer.

```json
{
  "data": {
    "premiumRequest": {
      "pospUserName": "66bb2378ae016500016e5a06",
      "personalDetails": {
        "customerName": "Rahul Sharma",
        "userMobile": "9876543210",
        "userEmail": "rahul.sharma@example.com",
        "customerId": "CUST001"
      },
      "businessType": "RENEWAL",
      "policyType": "COMPREHENSIVE",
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
      "idv": 0,
      "applicableNcb": 25,
      "addOns": [
        {
          "code": "ZERO_DEP",
          "selected": true
        },
        {
          "code": "RSA",
          "selected": false
        },
        {
          "code": "PA_OWNER_DRIVER",
          "selected": true
        }
      ],
      "partnerTracksLead": true,
      "saveCompleteRequest": true,
      "vertical": "TW"
    }
  }
}
```

---

### 1.3 Rollover — Insurer Switch (ROLLOVER)

Policy renewal where the customer is switching to a different insurer. `previousInsurer` differs from the target insurer being quoted.

```json
{
  "data": {
    "premiumRequest": {
      "pospUserName": "66bb2378ae016500016e5a06",
      "personalDetails": {
        "customerName": "Priya Mehta",
        "userMobile": "8765432109",
        "userEmail": "priya.mehta@example.com",
        "customerId": "CUST002"
      },
      "businessType": "ROLLOVER",
      "policyType": "COMPREHENSIVE",
      "vehicleDetails": {
        "make": "TVS",
        "model": "JUPITER",
        "variant": "ZX",
        "fuelType": "PETROL",
        "registrationNumber": "KA01XY5678",
        "rtoCode": "KA01",
        "manufacturingYear": "2020",
        "manufacturingMonth": 9,
        "registrationDate": "10-10-2020",
        "cubicCapacity": "110",
        "exShowroomPrice": 70000,
        "makeModelId": "TVS_JUPITER_110CC"
      },
      "previousPolicyDetails": {
        "previousInsurer": "HDFC",
        "previousPolicyNumber": "2823200142140100",
        "previousPolicyType": "COMPREHENSIVE",
        "odExpiryDate": "09-10-2025",
        "tpExpiryDate": "09-10-2025",
        "hasClaim": true,
        "previousNcb": 0,
        "isActualExpiryDate": true,
        "isTpExpiryDateSet": true
      },
      "idv": 42000,
      "applicableNcb": 0,
      "addOns": [
        {
          "code": "ZERO_DEP",
          "selected": false
        },
        {
          "code": "RSA",
          "selected": true
        },
        {
          "code": "ENGINE_PROTECT",
          "selected": false
        },
        {
          "code": "PA_OWNER_DRIVER",
          "selected": true
        },
        {
          "code": "PA_PILLION",
          "selected": false
        }
      ],
      "partnerTracksLead": true,
      "saveCompleteRequest": true,
      "vertical": "TW"
    }
  }
}
```

---

### 1.4 SAOD Renewal — Standalone OD with separate TP

Used when the vehicle has a long-term TP policy still active, and only OD is being renewed.

```json
{
  "data": {
    "premiumRequest": {
      "pospUserName": "66bb2378ae016500016e5a06",
      "personalDetails": {
        "customerName": "Arjun Nair",
        "userMobile": "9988776655",
        "userEmail": "arjun.nair@example.com",
        "customerId": "CUST003"
      },
      "businessType": "RENEWAL",
      "policyType": "OD",
      "vehicleDetails": {
        "make": "HERO",
        "model": "SPLENDOR PLUS",
        "variant": "KICK START",
        "fuelType": "PETROL",
        "registrationNumber": "DL05AB9876",
        "rtoCode": "DL05",
        "manufacturingYear": "2022",
        "manufacturingMonth": 1,
        "registrationDate": "15-02-2022",
        "cubicCapacity": "97",
        "exShowroomPrice": 68000,
        "makeModelId": "HERO_SPLENDORPLUS_97CC"
      },
      "previousPolicyDetails": {
        "previousInsurer": "ICICI",
        "previousPolicyNumber": "3005/123456789/00/000",
        "previousPolicyType": "OD",
        "odExpiryDate": "14-02-2026",
        "tpExpiryDate": "14-02-2027",
        "hasClaim": false,
        "previousNcb": 35,
        "isActualExpiryDate": true,
        "isTpExpiryDateSet": true
      },
      "idv": 0,
      "applicableNcb": 45,
      "addOns": [
        {
          "code": "ZERO_DEP",
          "selected": true
        },
        {
          "code": "NCB_PROTECT",
          "selected": true
        }
      ],
      "partnerTracksLead": true,
      "saveCompleteRequest": true,
      "vertical": "TW"
    }
  }
}
```

---

## 2) Field Reference

### `premiumRequest` top-level fields

| Field | Type | Required | Notes |
|---|---|---|---|
| `pospUserName` | string | yes | Partner/agent user ID |
| `personalDetails` | object | yes | Customer info |
| `businessType` | string | yes | `NEW` / `RENEWAL` / `ROLLOVER` |
| `policyType` | string | yes | `COMPREHENSIVE` / `TP` / `OD` |
| `vehicleDetails` | object | yes | Vehicle identity and attributes |
| `previousPolicyDetails` | object | required for RENEWAL / ROLLOVER | Previous policy info |
| `idv` | number | no | Send `0` for insurer-calculated IDV |
| `applicableNcb` | number | no | NCB % to apply (0/20/25/35/45/50) |
| `addOns` | array | no | Add-on selections |
| `partnerTracksLead` | boolean | no | Default `true` |
| `saveCompleteRequest` | boolean | no | Default `true` |
| `vertical` | string | yes | Always `"TW"` |

### `vehicleDetails` fields

| Field | Type | Required | Notes |
|---|---|---|---|
| `make` | string | yes | e.g. `"HONDA"`, `"TVS"`, `"HERO"` |
| `model` | string | yes | e.g. `"ACTIVA 6G"`, `"JUPITER"` |
| `variant` | string | no | e.g. `"STANDARD"`, `"ZX"` |
| `fuelType` | string | yes | `PETROL` / `ELECTRIC` |
| `registrationNumber` | string | yes | `"NEW"` for new vehicles, actual reg no. for renewals |
| `rtoCode` | string | yes | e.g. `"MH12"`, `"KA01"`, `"DL05"` |
| `manufacturingYear` | **string** | yes | 4-digit year as string, e.g. `"2024"` |
| `manufacturingMonth` | number | no | 1–12 |
| `registrationDate` | string | yes | `DD-MM-YYYY` |
| `cubicCapacity` | **string** | no | Engine CC as string, e.g. `"109"` |
| `exShowroomPrice` | number (long) | no | Ex-showroom price in INR |
| `makeModelId` | string | no | Internal make-model identifier |

### `previousPolicyDetails` fields

| Field | Type | Required | Notes |
|---|---|---|---|
| `previousInsurer` | string | yes | Insurer code, e.g. `"BAJAJ"`, `"HDFC"`. For RENEWAL matches the target insurer; for ROLLOVER differs from it |
| `previousPolicyNumber` | string | yes | Previous policy number |
| `previousPolicyType` | string | yes | `COMPREHENSIVE` / `TP` / `OD` |
| `odExpiryDate` | string | yes | `DD-MM-YYYY` |
| `tpExpiryDate` | string | no | `DD-MM-YYYY` — set for SAOD / long-term TP cases |
| `hasClaim` | boolean | yes | Whether a claim was made in the previous policy year |
| `previousNcb` | number | yes | NCB % on previous policy (0/20/25/35/45/50) |
| `isActualExpiryDate` | boolean | no | `true` if the vehicle expired within last 90 days |
| `isTpExpiryDateSet` | boolean | no | `true` if `tpExpiryDate` is known and set |

### Add-on codes

| Code | Description |
|---|---|
| `ZERO_DEP` | Zero Depreciation / Nil Dep |
| `RTI` | Return to Invoice |
| `RSA` | Roadside Assistance |
| `ENGINE_PROTECT` | Engine and Gearbox Protection |
| `KEY_REPLACE` | Key Replacement |
| `CONSUMABLES` | Consumables Cover |
| `NCB_PROTECT` | NCB Protection |
| `PA_OWNER_DRIVER` | Personal Accident — Owner Driver |
| `PA_PILLION` | Personal Accident — Pillion |
| `ACCESSORIES` | Electrical / Non-electrical Accessories |

---

## 3) Response Structure (for FE)

Wrapper:

```json
{
  "data": { "...QuotationResponse...": "..." },
  "meta": {
    "status": "SUCCESS",
    "error": false,
    "traceId": "...",
    "timestamp": "..."
  }
}
```

`data` fields:
- `productCode`
- `referenceId`
- `status`
- `error`
- `pendingKeyList`
- `premiumRequest`
- `quotes`
- `transactionSource`
- `transactionMode`

`data.quotes[*]` fields:
- `_id`, `referenceId`, `provider`, `productCode`, `planCode`, `quoteId`
- `partnerId`, `tenant`, `broker`, `status`
- `leadName`, `insurerName`, `insurerCode`
- `premium`, `tax`, `totalPremium`, `netPremium`, `currency`, `policyTerm`
- `stage`
- `pendingKeyList`, `errorMessage`
- `premiumResponse`

`premiumResponse` fields (TW-specific):
- identity/status: `requestId`, `uniqueId`, `insurerCode`, `insurerName`, `insurerQuoteId`, `premiumStatus`, `message`
- policy fields: `policyType`, `businessType`
- IDV: `idv`, `minIdv`, `maxIdv`
- premium breakdown: `odPremium`, `basicOdPremium`, `tpPremium`, `addOnPremium`, `ncbDiscount`, `totalPremium`, `netPremium`, `tax`
- NCB: `applicableNcb`
- add-ons: `addOns[]`, `addonBreakdown` (map of code → premium)

---

## 4) Response Examples

### 4.1 Pending

```json
{
  "data": {
    "productCode": "tw",
    "referenceId": "ATW-PEND-1",
    "pendingKeyList": [
      "tw$bajaj-tw"
    ],
    "quotes": [
      {
        "_id": "RID-P-1",
        "quoteId": "QID-P-1",
        "status": "pending",
        "planCode": "tw$bajaj-tw",
        "premiumResponse": {
          "insurerCode": "BAJAJ",
          "premiumStatus": "PENDING",
          "message": "QUOTE_IN_PROGRESS"
        }
      }
    ],
    "transactionSource": "API",
    "transactionMode": "ONLINE"
  },
  "meta": {
    "status": "SUCCESS",
    "error": false,
    "traceId": "...",
    "timestamp": "..."
  }
}
```

### 4.2 Success

```json
{
  "data": {
    "productCode": "tw",
    "referenceId": "ATW-S-1",
    "pendingKeyList": [],
    "quotes": [
      {
        "_id": "RID-S-1",
        "quoteId": "QID-S-1",
        "status": "success",
        "planCode": "tw$bajaj-tw",
        "premiumResponse": {
          "requestId": "ATW-S-1",
          "uniqueId": "uid-bajaj-1",
          "insurerCode": "BAJAJ",
          "insurerName": "Bajaj Allianz",
          "insurerQuoteId": "BAJAJ-Q-20240510-001",
          "premiumStatus": "SUCCESS",
          "message": "Success",
          "policyType": "COMPREHENSIVE",
          "businessType": "NEW",
          "idv": 72000,
          "minIdv": 64800,
          "maxIdv": 79200,
          "applicableNcb": 0,
          "basicOdPremium": 1870,
          "odPremium": 2244,
          "tpPremium": 714,
          "addOnPremium": 560,
          "ncbDiscount": 0,
          "netPremium": 3518,
          "tax": 633,
          "totalPremium": 4151,
          "addOns": [
            {
              "code": "ZERO_DEP",
              "selected": true,
              "premium": 374
            },
            {
              "code": "RSA",
              "selected": true,
              "premium": 186
            },
            {
              "code": "PA_OWNER_DRIVER",
              "selected": true,
              "premium": 341
            }
          ],
          "addonBreakdown": {
            "ZERO_DEP": 374,
            "RSA": 186,
            "PA_OWNER_DRIVER": 341
          }
        }
      }
    ]
  },
  "meta": {
    "status": "SUCCESS",
    "error": false,
    "traceId": "...",
    "timestamp": "..."
  }
}
```

### 4.3 Failure

```json
{
  "data": {
    "productCode": "tw",
    "referenceId": "ATW-F-1",
    "pendingKeyList": [],
    "quotes": [
      {
        "_id": "RID-F-1",
        "quoteId": "QID-F-1",
        "status": "failed",
        "planCode": "tw$hdfc-tw",
        "errorMessage": "VEHICLE_NOT_ELIGIBLE",
        "premiumResponse": {
          "insurerCode": "HDFC",
          "premiumStatus": "ERROR",
          "message": "VEHICLE_NOT_ELIGIBLE"
        }
      }
    ]
  },
  "meta": {
    "status": "SUCCESS",
    "error": false,
    "traceId": "...",
    "timestamp": "..."
  }
}
```

### 4.4 Multiple Quotes (mixed — pending / success / failed)

```json
{
  "data": {
    "productCode": "tw",
    "referenceId": "ATW-MIX-1",
    "pendingKeyList": [
      "tw$icici-tw"
    ],
    "quotes": [
      {
        "_id": "RID-M-1",
        "quoteId": "QID-M-1",
        "status": "success",
        "planCode": "tw$bajaj-tw",
        "premiumResponse": {
          "insurerCode": "BAJAJ",
          "premiumStatus": "SUCCESS",
          "policyType": "COMPREHENSIVE",
          "businessType": "RENEWAL",
          "idv": 45000,
          "minIdv": 40500,
          "maxIdv": 49500,
          "applicableNcb": 25,
          "basicOdPremium": 1260,
          "odPremium": 1512,
          "tpPremium": 714,
          "addOnPremium": 350,
          "ncbDiscount": 315,
          "netPremium": 2261,
          "tax": 407,
          "totalPremium": 2668
        }
      },
      {
        "_id": "RID-M-2",
        "quoteId": "QID-M-2",
        "status": "pending",
        "planCode": "tw$icici-tw",
        "premiumResponse": {
          "insurerCode": "ICICI",
          "premiumStatus": "PENDING",
          "message": "QUOTE_IN_PROGRESS"
        }
      },
      {
        "_id": "RID-M-3",
        "quoteId": "QID-M-3",
        "status": "failed",
        "planCode": "tw$hdfc-tw",
        "premiumResponse": {
          "insurerCode": "HDFC",
          "premiumStatus": "ERROR",
          "message": "NCB_MISMATCH"
        }
      }
    ]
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

## 5) GET /quotes and /poll

### GET /quotes

```
GET /api/minterprise/v2/products/tw/quotes?referenceId=ATW41N05KP9&includeRequest=false&filterValue=
```

| Param | Required | Notes |
|---|---|---|
| `referenceId` | yes | The quote reference ID |
| `includeRequest` | no | Default `false`. Set `true` to include `data.premiumRequest` in response |
| `filterValue` | no | Optional insurer/plan filter |

Response is the same shape as the POST response.

### GET /quotes/poll

```
GET /api/minterprise/v2/products/tw/quotes/poll?referenceId=ATW41N05KP9&uniqueId=uid-bajaj-1&keyList=tw%24bajaj-tw&keyList=tw%24icici-tw
```

| Param | Required | Notes |
|---|---|---|
| `referenceId` | yes | The quote reference ID |
| `uniqueId` | yes | The unique ID associated with the quote batch |
| `keyList` | yes | One or more `planCode` keys to poll. Repeatable param: `&keyList=tw%24bajaj-tw&keyList=tw%24icici-tw` |

All three params are mandatory — the server returns an error if any are missing or empty.

Response is the same shape as the POST response. FE keeps polling until `pendingKeyList` is empty.

---

## 6) Complete Full Response JSON (authoritative)

Full response for a RENEWAL quote across three insurers (Bajaj, ICICI, HDFC), all succeeded.

```json
{
  "data": {
    "productCode": "tw",
    "referenceId": "ATW41N05KP9",
    "pendingKeyList": [],
    "quotes": [
      {
        "_id": "RID-TW-1",
        "quoteId": "QID-TW-1",
        "status": "success",
        "planCode": "tw$bajaj-tw",
        "premiumResponse": {
          "requestId": "ATW41N05KP9",
          "uniqueId": "uid-bajaj-1",
          "insurerCode": "BAJAJ",
          "insurerName": "Bajaj Allianz",
          "insurerQuoteId": "BAJAJ-Q-20240510-001",
          "premiumStatus": "SUCCESS",
          "message": "Success",
          "policyType": "COMPREHENSIVE",
          "businessType": "RENEWAL",
          "idv": 45000,
          "minIdv": 40500,
          "maxIdv": 49500,
          "applicableNcb": 25,
          "basicOdPremium": 1260,
          "odPremium": 1512,
          "tpPremium": 714,
          "addOnPremium": 560,
          "ncbDiscount": 315,
          "netPremium": 2471,
          "tax": 445,
          "totalPremium": 2916,
          "addOns": [
            {
              "code": "ZERO_DEP",
              "selected": true,
              "premium": 374
            },
            {
              "code": "RSA",
              "selected": false,
              "premium": 0
            },
            {
              "code": "PA_OWNER_DRIVER",
              "selected": true,
              "premium": 186
            }
          ],
          "addonBreakdown": {
            "ZERO_DEP": 374,
            "PA_OWNER_DRIVER": 186
          }
        }
      },
      {
        "_id": "RID-TW-2",
        "quoteId": "QID-TW-2",
        "status": "success",
        "planCode": "tw$icici-tw",
        "premiumResponse": {
          "requestId": "ATW41N05KP9",
          "uniqueId": "uid-icici-1",
          "insurerCode": "ICICI",
          "insurerName": "ICICI Lombard",
          "insurerQuoteId": "ICL-Q-20240510-002",
          "premiumStatus": "SUCCESS",
          "message": "Success",
          "policyType": "COMPREHENSIVE",
          "businessType": "RENEWAL",
          "idv": 45000,
          "minIdv": 40500,
          "maxIdv": 49500,
          "applicableNcb": 25,
          "basicOdPremium": 1215,
          "odPremium": 1458,
          "tpPremium": 714,
          "addOnPremium": 490,
          "ncbDiscount": 304,
          "netPremium": 2358,
          "tax": 425,
          "totalPremium": 2783,
          "addOns": [
            {
              "code": "ZERO_DEP",
              "selected": true,
              "premium": 304
            },
            {
              "code": "RSA",
              "selected": false,
              "premium": 0
            },
            {
              "code": "PA_OWNER_DRIVER",
              "selected": true,
              "premium": 186
            }
          ],
          "addonBreakdown": {
            "ZERO_DEP": 304,
            "PA_OWNER_DRIVER": 186
          }
        }
      },
      {
        "_id": "RID-TW-3",
        "quoteId": "QID-TW-3",
        "status": "success",
        "planCode": "tw$hdfc-tw",
        "premiumResponse": {
          "requestId": "ATW41N05KP9",
          "uniqueId": "uid-hdfc-1",
          "insurerCode": "HDFC",
          "insurerName": "HDFC ERGO",
          "insurerQuoteId": "HDFC-Q-20240510-003",
          "premiumStatus": "SUCCESS",
          "message": "Success",
          "policyType": "COMPREHENSIVE",
          "businessType": "RENEWAL",
          "idv": 45000,
          "minIdv": 40500,
          "maxIdv": 49500,
          "applicableNcb": 25,
          "basicOdPremium": 1190,
          "odPremium": 1428,
          "tpPremium": 714,
          "addOnPremium": 462,
          "ncbDiscount": 298,
          "netPremium": 2306,
          "tax": 415,
          "totalPremium": 2721,
          "addOns": [
            {
              "code": "ZERO_DEP",
              "selected": true,
              "premium": 276
            },
            {
              "code": "RSA",
              "selected": false,
              "premium": 0
            },
            {
              "code": "PA_OWNER_DRIVER",
              "selected": true,
              "premium": 186
            }
          ],
          "addonBreakdown": {
            "ZERO_DEP": 276,
            "PA_OWNER_DRIVER": 186
          }
        }
      }
    ]
  },
  "meta": {
    "status": "SUCCESS",
    "error": false,
    "traceId": "6997cc25a2396d59a5b88585cb8fe4d4",
    "timestamp": "2026-05-19T10:30:00.000000000"
  }
}
```
