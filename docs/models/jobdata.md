# JobData

Returns the job object.

## Example Usage

```typescript
import { JobData } from "@dailypay/dailypay/models";

let value: JobData = {
  data: {
    type: "jobs",
    id: "e9d84b0d-92ba-43c9-93bf-7c993313fa6f",
    attributes: {
      externalIdentifiers: {
        "primary_identifier": "0123456789",
      },
      firstName: "Edith",
      lastName: "Clarke",
      activationStatus: "DEACTIVATED",
      wageRate: {
        amount: 2500,
        currency: "USD",
        frequency: "HOURLY",
      },
      title: "Computer",
      department: "Finance",
      location: "New York, New York",
      directDepositStatus: "SETUP_COMPLETE",
    },
    links: {
      self:
        "https://api.dailypay.com/rest/jobs/e9d84b0d-92ba-43c9-93bf-7c993313fa6f",
    },
    relationships: {
      person: {
        data: {
          type: "people",
          id: "3fa8f641-5717-4562-b3fc-2c963f66afa6",
        },
      },
      organization: {
        data: {
          type: "organizations",
          id: "f0b30634-108c-439c-a8c1-c6a91197f022",
        },
      },
      directDepositDefaultDepository: {
        data: {
          type: "accounts",
          id: "2bc7d781-3247-46f6-b60f-4090d214936a",
        },
      },
      directDepositDefaultCard: {
        data: {
          type: "accounts",
          id: "2bc7d781-3247-46f6-b60f-4090d214936a",
        },
      },
    },
  },
  included: [
    {
      id: "2bc7d781-3247-46f6-b60f-4090d214936a",
      type: "accounts",
      attributes: {
        accountVerificationStatus: "VERIFIED",
        accountBalances: {
          available: 12000,
          current: 50000,
          currency: "USD",
        },
        accountCapabilities: {
          transferDestination: [
            {
              schedule: "WITHIN_THIRTY_MINUTES",
              fee: 300,
              currency: "USD",
            },
            {
              schedule: "NEXT_BUSINESS_DAY",
              fee: 0,
              currency: "USD",
            },
          ],
        },
        name: "DailyPay Pay Balance",
        accountType: "EARNINGS_BALANCE",
        subtype: "ODP",
        details: {},
      },
      links: {
        self:
          "https://api.dailypay.com/rest/accounts/2bc7d781-3247-46f6-b60f-4090d214936a",
      },
      relationships: {
        person: {
          data: {
            type: "people",
            id: "3fa8f641-5717-4562-b3fc-2c963f66afa6",
          },
        },
      },
    },
  ],
};
```

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `data`                                                                           | [models.JobResource](../models/jobresource.md)                                   | :heavy_check_mark:                                                               | A job describes the financial relationship between a person and an organization. |
| `included`                                                                       | [models.AccountResource](../models/accountresource.md)[]                         | :heavy_minus_sign:                                                               | N/A                                                                              |