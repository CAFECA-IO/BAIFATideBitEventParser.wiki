# API v1.0.0
- url: http://119.8.238.40:3000/

## List Tidebit events
- description: The `listEvents` function retrieves a list of Tidebit events from a database. It allows for flexible searching based on time or ID ranges. Users can specify a search query using either a pair of Unix timestamps (`begin` and `end`) to filter events by their occurrence time, or by a range of IDs (`beginId` and `endId`) to filter events by their database IDs. If both time-based (`begin`, `end`) and ID-based (`beginId`, `endId`) filters are provided, the function prioritizes the time-based filters and ignores the ID-based ones. By default, the function returns up to 100 events per query to manage response sizes and performance. This limit helps ensure that the data returned is manageable for both the server processing the request and the client receiving the data.

### Request
#### Request url
```typescript
GET /api/v1/events
```

#### params
| name      | type    | description     | required | default |
| --------  | ------- | --------------- | -------- | ------- |
| beginId   | number  | 起始的 event id  | false    | 1       |
| endId     | number  | 結束的 event id  | false    | 100     |
| begin     | number  | 起始的 event timestamp(s)  | false    | -       |
| end       | number  | 結束的 event timestamp(s)  | false    | -       |
| limit     | number  | 回傳長度限制  | false    | 100     |

#### Request Example
```typescript=
GET `http://119.8.238.40:3000/api/v1/events?beginId=1&endId=100`
```
### Response
#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | BaiFa-TideBit api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | Event[]  | null| response data |

#### Response Example
- 成功的回傳
```json
{
  powerby: "TideBit-DeFi api 1.0.0",
  success: true,
  code: "00000000",
  message: "Result of Tidebit events",
  payload: [
    {
      id: 1,
      occurredAt: 1498184811,
      type: "DEPOSIT",
      eventCode: "E00010003",
      details: {
        EP001: 0.01,
        EP002: 0,
        EP003: 0,
        EP004: "2017-06-23T02:26:51.000Z",
        EP005: 0,
      },
      occurred_at: 1498184811,
      createdAt: 1709740049,
    },
    {
      id: 2,
      occurredAt: 1498436943,
      type: "DEPOSIT",
      eventCode: "E00010002",
      details: {
        EP001: 0.01,
        EP002: 0,
        EP003: 0,
        EP004: "2017-06-26T00:29:03.000Z",
        EP005: 0,
      },
      occurred_at: 1498436943,
      createdAt: 1709740049,
    },
    {
      id: 3,
      occurredAt: 1498437242,
      type: "SPOT_TRADE",
      eventCode: "E00020006",
      details: {
        EP001: 0.01,
        EP002: 3,
        EP003: "2017-06-26T00:34:02.000Z",
      },
      occurred_at: 1498437242,
      createdAt: 1709740049,
    },
    {
      id: 4,
      occurredAt: 1498437269,
      type: "SPOT_TRADE_CANCEL",
      eventCode: "E00020018",
      details: {
        EP001: 0.01,
        EP002: 3,
        EP003: "2017-06-26T00:34:29.000Z",
      },
      occurred_at: 1498437269,
      createdAt: 1709740049,
    },
    ...
  ],
};

```
- 失敗的回傳
```json
{
    "powerby": "BaiFa-TideBit api 1.0.0",
    "success": false,
    "code":  "09000000",
    "message": "Internal Server Error",
    "payload": null
}
```
