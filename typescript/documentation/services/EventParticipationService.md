# EventParticipationService

A list of all methods in the `EventParticipationService` service. Click on the method name to view detailed information about that method.

| Methods                                                                                                                               | Description |
| :------------------------------------------------------------------------------------------------------------------------------------ | :---------- |
| [eventParticipationControllerCreate](#eventparticipationcontrollercreate)                                                             |             |
| [eventParticipationControllerGetLatestEventParticipation](#eventparticipationcontrollergetlatesteventparticipation)                   |             |
| [eventParticipationControllerCreateParticipationFromThirdParty](#eventparticipationcontrollercreateparticipationfromthirdparty)       |             |
| [eventParticipationControllerCreateParticipationFromRegistrations](#eventparticipationcontrollercreateparticipationfromregistrations) |             |
| [eventParticipationControllerInitParticipation](#eventparticipationcontrollerinitparticipation)                                       |             |
| [eventParticipationControllerGetUpdateHistory](#eventparticipationcontrollergetupdatehistory)                                         |             |
| [eventParticipationControllerGetAllParticipants](#eventparticipationcontrollergetallparticipants)                                     |             |

## eventParticipationControllerCreate

- HTTP Method: `POST`
- Endpoint: `/v2/event_participation`

**Parameters**

| Name | Type                                                                            | Required | Description       |
| :--- | :------------------------------------------------------------------------------ | :------- | :---------------- |
| body | [CreateEventParticipationRequest](../models/CreateEventParticipationRequest.md) | ✅       | The request body. |

**Example Usage Code Snippet**

```typescript
import { CreateEventParticipationRequest, Sdk } from 'sdk';

(async () => {
  const sdk = new Sdk({
    token: 'YOUR_TOKEN',
  });

  const createEventParticipationRequest: CreateEventParticipationRequest = {
    eventId: {},
    finalCount: 4.64,
    takenFrom: 'takenFrom',
    isHybrid: true,
    isVerified: true,
    participants: ['participants'],
  };

  const { data } = await sdk.eventParticipation.eventParticipationControllerCreate(createEventParticipationRequest);

  console.log(data);
})();
```

## eventParticipationControllerGetLatestEventParticipation

- HTTP Method: `GET`
- Endpoint: `/v2/event_participation/event/{eventId}/latest`

**Example Usage Code Snippet**

```typescript
import { Sdk } from 'sdk';

(async () => {
  const sdk = new Sdk({
    token: 'YOUR_TOKEN',
  });

  const { data } = await sdk.eventParticipation.eventParticipationControllerGetLatestEventParticipation();

  console.log(data);
})();
```

## eventParticipationControllerCreateParticipationFromThirdParty

- HTTP Method: `POST`
- Endpoint: `/v2/event_participation/event/{eventId}/third_party_int`

**Example Usage Code Snippet**

```typescript
import { Sdk } from 'sdk';

(async () => {
  const sdk = new Sdk({
    token: 'YOUR_TOKEN',
  });

  const { data } = await sdk.eventParticipation.eventParticipationControllerCreateParticipationFromThirdParty();

  console.log(data);
})();
```

## eventParticipationControllerCreateParticipationFromRegistrations

- HTTP Method: `POST`
- Endpoint: `/v2/event_participation/event/{eventId}/registration`

**Parameters**

| Name    | Type   | Required | Description |
| :------ | :----- | :------- | :---------- |
| eventId | string | ✅       |             |

**Example Usage Code Snippet**

```typescript
import { Sdk } from 'sdk';

(async () => {
  const sdk = new Sdk({
    token: 'YOUR_TOKEN',
  });

  const { data } =
    await sdk.eventParticipation.eventParticipationControllerCreateParticipationFromRegistrations('eventId');

  console.log(data);
})();
```

## eventParticipationControllerInitParticipation

- HTTP Method: `POST`
- Endpoint: `/v2/event_participation/initialize`

**Parameters**

| Name | Type                                                              | Required | Description       |
| :--- | :---------------------------------------------------------------- | :------- | :---------------- |
| body | [InitParticipationRequest](../models/InitParticipationRequest.md) | ✅       | The request body. |

**Example Usage Code Snippet**

```typescript
import { InitParticipationRequest, Sdk } from 'sdk';

(async () => {
  const sdk = new Sdk({
    token: 'YOUR_TOKEN',
  });

  const initParticipationRequest: InitParticipationRequest = {
    eventId: {},
    isHybrid: true,
    meetingId: 'meetingId',
    meetingParticipants: ['meetingParticipants'],
  };

  const { data } = await sdk.eventParticipation.eventParticipationControllerInitParticipation(initParticipationRequest);

  console.log(data);
})();
```

## eventParticipationControllerGetUpdateHistory

- HTTP Method: `GET`
- Endpoint: `/v2/event_participation/event/{eventId}/history`

**Example Usage Code Snippet**

```typescript
import { Sdk } from 'sdk';

(async () => {
  const sdk = new Sdk({
    token: 'YOUR_TOKEN',
  });

  const { data } = await sdk.eventParticipation.eventParticipationControllerGetUpdateHistory();

  console.log(data);
})();
```

## eventParticipationControllerGetAllParticipants

- HTTP Method: `GET`
- Endpoint: `/v2/event_participation/event/{eventId}/participants`

**Example Usage Code Snippet**

```typescript
import { Sdk } from 'sdk';

(async () => {
  const sdk = new Sdk({
    token: 'YOUR_TOKEN',
  });

  const { data } = await sdk.eventParticipation.eventParticipationControllerGetAllParticipants();

  console.log(data);
})();
```

<!-- This file was generated by liblab | https://liblab.com/ -->
