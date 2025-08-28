# ChampionsConfigService

A list of all methods in the `ChampionsConfigService` service. Click on the method name to view detailed information about that method.

| Methods                                                             | Description |
| :------------------------------------------------------------------ | :---------- |
| [championsConfigControllerCreate](#championsconfigcontrollercreate) |             |
| [championsConfigControllerUpdate](#championsconfigcontrollerupdate) |             |
| [championsConfigControllerGet](#championsconfigcontrollerget)       |             |
| [championsConfigControllerNewSsp](#championsconfigcontrollernewssp) |             |

## championsConfigControllerCreate

- HTTP Method: `POST`
- Endpoint: `/v2/champions-config`

**Parameters**

| Name | Type                                                                      | Required | Description       |
| :--- | :------------------------------------------------------------------------ | :------- | :---------------- |
| body | [CreateChampionsConfigRequest](../models/CreateChampionsConfigRequest.md) | ✅       | The request body. |

**Example Usage Code Snippet**

```typescript
import { CreateChampionsConfigRequest, Sdk } from 'sdk';

(async () => {
  const sdk = new Sdk({
    token: 'YOUR_TOKEN',
  });

  const createChampionsConfigRequest: CreateChampionsConfigRequest = {
    slug: 'slug',
    allowedConfirmItems: 'allowedConfirmItems',
    inPersonTat: {},
    virtualTat: {},
    charityFormLink: 'charityFormLink',
    analyticsUrl: 'analyticsUrl',
    portalUrl: 'portalUrl',
    customBookingUrl: 'customBookingUrl',
    clientId: {},
    showLogoOnChampionsPage: true,
    showGptOnPostBookingPage: true,
    showGptOnDashboardPage: true,
    showGptOnDetailsPage: true,
    allowedLastBookingDate: 'allowedLastBookingDate',
    allowedFirstBookingDate: 'allowedFirstBookingDate',
    showCostOnChampionsPage: true,
    defaultEventFormat: 'defaultEventFormat',
    isAsyncPossible: true,
    isGridViewToggleEnabled: true,
    isInventoryBasedOutdoorEnabled: true,
    showPreEventFormOnEtp: true,
    showOnlyAggregators: true,
  };

  const { data } = await sdk.championsConfig.championsConfigControllerCreate(createChampionsConfigRequest);

  console.log(data);
})();
```

## championsConfigControllerUpdate

- HTTP Method: `PUT`
- Endpoint: `/v2/champions-config/{id}`

**Parameters**

| Name | Type                                                                      | Required | Description       |
| :--- | :------------------------------------------------------------------------ | :------- | :---------------- |
| body | [UpdateChampionsConfigRequest](../models/UpdateChampionsConfigRequest.md) | ✅       | The request body. |

**Example Usage Code Snippet**

```typescript
import { Sdk, UpdateChampionsConfigRequest } from 'sdk';

(async () => {
  const sdk = new Sdk({
    token: 'YOUR_TOKEN',
  });

  const updateChampionsConfigRequest: UpdateChampionsConfigRequest = {
    slug: 'slug',
    allowedConfirmItems: 'allowedConfirmItems',
    inPersonTat: 6.35,
    virtualTat: 3.41,
    charityFormLink: 'charityFormLink',
    analyticsUrl: 'analyticsUrl',
    portalUrl: 'portalUrl',
    customBookingUrl: 'customBookingUrl',
    showLogoOnChampionsPage: true,
    showGptOnPostBookingPage: true,
    showGptOnDashboardPage: true,
    showGptOnDetailsPage: true,
    allowedLastBookingDate: 'allowedLastBookingDate',
    allowedFirstBookingDate: 'allowedFirstBookingDate',
    showCostOnChampionsPage: true,
    defaultEventFormat: 'defaultEventFormat',
    isAsyncPossible: true,
    isGridViewToggleEnabled: true,
    isInventoryBasedOutdoorEnabled: true,
    showPreEventFormOnEtp: true,
    showOnlyAggregators: true,
  };

  const { data } = await sdk.championsConfig.championsConfigControllerUpdate(updateChampionsConfigRequest);

  console.log(data);
})();
```

## championsConfigControllerGet

- HTTP Method: `GET`
- Endpoint: `/v2/champions-config/client/{clientId}`

**Parameters**

| Name     | Type   | Required | Description |
| :------- | :----- | :------- | :---------- |
| clientId | string | ✅       |             |

**Example Usage Code Snippet**

```typescript
import { Sdk } from 'sdk';

(async () => {
  const sdk = new Sdk({
    token: 'YOUR_TOKEN',
  });

  const { data } = await sdk.championsConfig.championsConfigControllerGet('clientId');

  console.log(data);
})();
```

## championsConfigControllerNewSsp

- HTTP Method: `POST`
- Endpoint: `/v2/champions-config/new-ssp/{clientId}`

**Parameters**

| Name     | Type   | Required | Description |
| :------- | :----- | :------- | :---------- |
| clientId | string | ✅       |             |

**Example Usage Code Snippet**

```typescript
import { Sdk } from 'sdk';

(async () => {
  const sdk = new Sdk({
    token: 'YOUR_TOKEN',
  });

  const { data } = await sdk.championsConfig.championsConfigControllerNewSsp('clientId');

  console.log(data);
})();
```

<!-- This file was generated by liblab | https://liblab.com/ -->
