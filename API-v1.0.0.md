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
GET `http://119.8.238.40:3000/api/v1/events?beginId=201&endId=300`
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
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "result of shared CFD trade",
    "payload":[
{
"id": 201,
"occurredAt": 1499214327,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 391.506209,
"EP002": 0.2161,
"EP003": "2017-07-05T00:25:27.000Z"
},
"occurred_at": 1499214327,
"createdAt": 1709740049
},
{
"id": 202,
"occurredAt": 1499214327,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 876.365424,
"EP002": 0.4884,
"EP003": "2017-07-05T00:25:27.000Z"
},
"occurred_at": 1499214327,
"createdAt": 1709740049
},
{
"id": 203,
"occurredAt": 1499214327,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 1986.799772,
"EP002": 1.1311,
"EP003": "2017-07-05T00:25:27.000Z"
},
"occurred_at": 1499214327,
"createdAt": 1709740049
},
{
"id": 204,
"occurredAt": 1499214327,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 1457.525822,
"EP002": 0.8429,
"EP003": "2017-07-05T00:25:27.000Z"
},
"occurred_at": 1499214327,
"createdAt": 1709740049
},
{
"id": 205,
"occurredAt": 1499214327,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 2475.831805,
"EP002": 1.4659,
"EP003": "2017-07-05T00:25:27.000Z"
},
"occurred_at": 1499214327,
"createdAt": 1709740049
},
{
"id": 206,
"occurredAt": 1499214327,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 656.657631,
"EP002": 0.3917,
"EP003": "2017-07-05T00:25:27.000Z"
},
"occurred_at": 1499214327,
"createdAt": 1709740049
},
{
"id": 207,
"occurredAt": 1499214339,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 4.1283,
"EP002": 8514.494901,
"EP003": "2017-07-05T00:25:39.000Z"
},
"occurred_at": 1499214339,
"createdAt": 1709740049
},
{
"id": 208,
"occurredAt": 1499214467,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 3.8785,
"EP002": 8023.7632300000005,
"EP003": "2017-07-05T00:27:47.000Z"
},
"occurred_at": 1499214467,
"createdAt": 1709740049
},
{
"id": 209,
"occurredAt": 1499214470,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 6.1847,
"EP002": 12818.718455000002,
"EP003": "2017-07-05T00:27:50.000Z"
},
"occurred_at": 1499214470,
"createdAt": 1709740049
},
{
"id": 210,
"occurredAt": 1499214470,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 2.1631,
"EP002": 4564.184262,
"EP003": "2017-07-05T00:27:50.000Z"
},
"occurred_at": 1499214470,
"createdAt": 1709740049
},
{
"id": 211,
"occurredAt": 1499214471,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 0.4681,
"EP002": 989.184239,
"EP003": "2017-07-05T00:27:51.000Z"
},
"occurred_at": 1499214471,
"createdAt": 1709740049
},
{
"id": 212,
"occurredAt": 1499214471,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 0.4867,
"EP002": 1030.012944,
"EP003": "2017-07-05T00:27:51.000Z"
},
"occurred_at": 1499214471,
"createdAt": 1709740049
},
{
"id": 213,
"occurredAt": 1499214471,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 2.2314,
"EP002": 4751.141507999999,
"EP003": "2017-07-05T00:27:51.000Z"
},
"occurred_at": 1499214471,
"createdAt": 1709740049
},
{
"id": 214,
"occurredAt": 1499214471,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 0.6121,
"EP002": 1305.089015,
"EP003": "2017-07-05T00:27:51.000Z"
},
"occurred_at": 1499214471,
"createdAt": 1709740049
},
{
"id": 215,
"occurredAt": 1499214471,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 6.4559,
"EP002": 13908.203606000001,
"EP003": "2017-07-05T00:27:51.000Z"
},
"occurred_at": 1499214471,
"createdAt": 1709740050
},
{
"id": 216,
"occurredAt": 1499214471,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 0.3051,
"EP002": 672.5746439999999,
"EP003": "2017-07-05T00:27:51.000Z"
},
"occurred_at": 1499214471,
"createdAt": 1709740050
},
{
"id": 217,
"occurredAt": 1499214475,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 0.6537,
"EP002": 1451.3708879999997,
"EP003": "2017-07-05T00:27:55.000Z"
},
"occurred_at": 1499214475,
"createdAt": 1709740050
},
{
"id": 218,
"occurredAt": 1499214475,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 0.5215,
"EP002": 1164.3582649999998,
"EP003": "2017-07-05T00:27:55.000Z"
},
"occurred_at": 1499214475,
"createdAt": 1709740050
},
{
"id": 219,
"occurredAt": 1499214476,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 0.6093,
"EP002": 1369.1092859999999,
"EP003": "2017-07-05T00:27:56.000Z"
},
"occurred_at": 1499214476,
"createdAt": 1709740050
},
{
"id": 220,
"occurredAt": 1499214476,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 1.1672,
"EP002": 2653.921,
"EP003": "2017-07-05T00:27:56.000Z"
},
"occurred_at": 1499214476,
"createdAt": 1709740050
},
{
"id": 221,
"occurredAt": 1499214476,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 0.0709,
"EP002": 161.320897,
"EP003": "2017-07-05T00:27:56.000Z"
},
"occurred_at": 1499214476,
"createdAt": 1709740050
},
{
"id": 222,
"occurredAt": 1499214476,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 0.2696,
"EP002": 614.87672,
"EP003": "2017-07-05T00:27:56.000Z"
},
"occurred_at": 1499214476,
"createdAt": 1709740050
},
{
"id": 223,
"occurredAt": 1499214476,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 4.1998,
"EP002": 9846.809082,
"EP003": "2017-07-05T00:27:56.000Z"
},
"occurred_at": 1499214476,
"createdAt": 1709740050
},
{
"id": 224,
"occurredAt": 1499214476,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 1.0723,
"EP002": 2596.477943,
"EP003": "2017-07-05T00:27:56.000Z"
},
"occurred_at": 1499214476,
"createdAt": 1709740050
},
{
"id": 225,
"occurredAt": 1499214813,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 2255.84644,
"EP002": 1.1222,
"EP003": "2017-07-05T00:33:33.000Z"
},
"occurred_at": 1499214813,
"createdAt": 1709740050
},
{
"id": 226,
"occurredAt": 1499214827,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 4.1283,
"EP002": 8514.494901,
"EP003": "2017-07-05T00:33:47.000Z"
},
"occurred_at": 1499214827,
"createdAt": 1709740050
},
{
"id": 227,
"occurredAt": 1499214832,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 12417.833736,
"EP002": 6.2271,
"EP003": "2017-07-05T00:33:52.000Z"
},
"occurred_at": 1499214832,
"createdAt": 1709740050
},
{
"id": 228,
"occurredAt": 1499214832,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 3.8785,
"EP002": 8023.7632300000005,
"EP003": "2017-07-05T00:33:52.000Z"
},
"occurred_at": 1499214832,
"createdAt": 1709740050
},
{
"id": 229,
"occurredAt": 1499214836,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 1901.019747,
"EP002": 0.9537,
"EP003": "2017-07-05T00:33:56.000Z"
},
"occurred_at": 1499214836,
"createdAt": 1709740050
},
{
"id": 230,
"occurredAt": 1499214838,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 6.1847,
"EP002": 12818.718455000002,
"EP003": "2017-07-05T00:33:58.000Z"
},
"occurred_at": 1499214838,
"createdAt": 1709740050
},
{
"id": 231,
"occurredAt": 1499214998,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 1552.010379,
"EP002": 0.7663,
"EP003": "2017-07-05T00:36:38.000Z"
},
"occurred_at": 1499214998,
"createdAt": 1709740050
},
{
"id": 232,
"occurredAt": 1499215013,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 5003.052048,
"EP002": 2.4912,
"EP003": "2017-07-05T00:36:53.000Z"
},
"occurred_at": 1499215013,
"createdAt": 1709740050
},
{
"id": 233,
"occurredAt": 1499215014,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 80.239699,
"EP002": 0.0401,
"EP003": "2017-07-05T00:36:54.000Z"
},
"occurred_at": 1499215014,
"createdAt": 1709740050
},
{
"id": 234,
"occurredAt": 1499215041,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 0.1668,
"EP002": 345.778068,
"EP003": "2017-07-05T00:37:21.000Z"
},
"occurred_at": 1499215041,
"createdAt": 1709740050
},
{
"id": 235,
"occurredAt": 1499215043,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 17.856,
"EP002": 37345.824,
"EP003": "2017-07-05T00:37:23.000Z"
},
"occurred_at": 1499215043,
"createdAt": 1709740050
},
{
"id": 236,
"occurredAt": 1499215058,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 1.8458,
"EP002": 3900.08311,
"EP003": "2017-07-05T00:37:38.000Z"
},
"occurred_at": 1499215058,
"createdAt": 1709740050
},
{
"id": 237,
"occurredAt": 1499215214,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 4290.278955,
"EP002": 0.2195,
"EP003": "2017-07-05T00:40:14.000Z"
},
"occurred_at": 1499215214,
"createdAt": 1709740050
},
{
"id": 238,
"occurredAt": 1499215214,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 0.0053,
"EP002": 824.360569,
"EP003": "2017-07-05T00:40:14.000Z"
},
"occurred_at": 1499215214,
"createdAt": 1709740050
},
{
"id": 239,
"occurredAt": 1499215214,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 1905.704775,
"EP002": 0.0975,
"EP003": "2017-07-05T00:40:14.000Z"
},
"occurred_at": 1499215214,
"createdAt": 1709740050
},
{
"id": 240,
"occurredAt": 1499215214,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 1.504,
"EP002": 235043.01440000001,
"EP003": "2017-07-05T00:40:14.000Z"
},
"occurred_at": 1499215214,
"createdAt": 1709740050
},
{
"id": 241,
"occurredAt": 1499215214,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 10377.184436,
"EP002": 0.5378,
"EP003": "2017-07-05T00:40:14.000Z"
},
"occurred_at": 1499215214,
"createdAt": 1709740050
},
{
"id": 242,
"occurredAt": 1499215214,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 1.6266,
"EP002": 255301.929444,
"EP003": "2017-07-05T00:40:14.000Z"
},
"occurred_at": 1499215214,
"createdAt": 1709740050
},
{
"id": 243,
"occurredAt": 1499215260,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 3204.368568,
"EP002": 0.1637,
"EP003": "2017-07-05T00:41:00.000Z"
},
"occurred_at": 1499215260,
"createdAt": 1709740050
},
{
"id": 244,
"occurredAt": 1499215261,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 6099.611033,
"EP002": 0.3137,
"EP003": "2017-07-05T00:41:01.000Z"
},
"occurred_at": 1499215261,
"createdAt": 1709740050
},
{
"id": 245,
"occurredAt": 1499215261,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 1304.371068,
"EP002": 0.0676,
"EP003": "2017-07-05T00:41:01.000Z"
},
"occurred_at": 1499215261,
"createdAt": 1709740050
},
{
"id": 246,
"occurredAt": 1499215263,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 1.8919,
"EP002": 38151.506749,
"EP003": "2017-07-05T00:41:03.000Z"
},
"occurred_at": 1499215263,
"createdAt": 1709740050
},
{
"id": 247,
"occurredAt": 1499215264,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 0.4737,
"EP002": 9565.191987,
"EP003": "2017-07-05T00:41:04.000Z"
},
"occurred_at": 1499215264,
"createdAt": 1709740050
},
{
"id": 248,
"occurredAt": 1499215265,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 2.0249,
"EP002": 41275.176869,
"EP003": "2017-07-05T00:41:05.000Z"
},
"occurred_at": 1499215265,
"createdAt": 1709740050
},
{
"id": 249,
"occurredAt": 1499215764,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 1500,
"EP002": 1,
"EP003": "2017-07-05T00:49:24.000Z"
},
"occurred_at": 1499215764,
"createdAt": 1709740050
},
{
"id": 250,
"occurredAt": 1499216424,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 1552.010379,
"EP002": 0.7663,
"EP003": "2017-07-05T01:00:24.000Z"
},
"occurred_at": 1499216424,
"createdAt": 1709740050
},
{
"id": 251,
"occurredAt": 1499216425,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 0.1668,
"EP002": 345.778068,
"EP003": "2017-07-05T01:00:25.000Z"
},
"occurred_at": 1499216425,
"createdAt": 1709740050
},
{
"id": 252,
"occurredAt": 1499216425,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 5003.052048,
"EP002": 2.4912,
"EP003": "2017-07-05T01:00:25.000Z"
},
"occurred_at": 1499216425,
"createdAt": 1709740050
},
{
"id": 253,
"occurredAt": 1499216425,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 17.856,
"EP002": 37345.824,
"EP003": "2017-07-05T01:00:25.000Z"
},
"occurred_at": 1499216425,
"createdAt": 1709740050
},
{
"id": 254,
"occurredAt": 1499216425,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 80.239699,
"EP002": 0.0401,
"EP003": "2017-07-05T01:00:25.000Z"
},
"occurred_at": 1499216425,
"createdAt": 1709740050
},
{
"id": 255,
"occurredAt": 1499216425,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 1.8458,
"EP002": 3900.08311,
"EP003": "2017-07-05T01:00:25.000Z"
},
"occurred_at": 1499216425,
"createdAt": 1709740050
},
{
"id": 256,
"occurredAt": 1499216427,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 705.663672,
"EP002": 0.3459,
"EP003": "2017-07-05T01:00:27.000Z"
},
"occurred_at": 1499216427,
"createdAt": 1709740050
},
{
"id": 257,
"occurredAt": 1499216428,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 1105.637283,
"EP002": 0.5427,
"EP003": "2017-07-05T01:00:28.000Z"
},
"occurred_at": 1499216428,
"createdAt": 1709740050
},
{
"id": 258,
"occurredAt": 1499216429,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 6609.847584,
"EP002": 3.2932,
"EP003": "2017-07-05T01:00:29.000Z"
},
"occurred_at": 1499216429,
"createdAt": 1709740050
},
{
"id": 259,
"occurredAt": 1499216430,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 0.7848,
"EP002": 1636.0961040000002,
"EP003": "2017-07-05T01:00:30.000Z"
},
"occurred_at": 1499216430,
"createdAt": 1709740050
},
{
"id": 260,
"occurredAt": 1499216430,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 11.2973,
"EP002": 23686.145126,
"EP003": "2017-07-05T01:00:30.000Z"
},
"occurred_at": 1499216430,
"createdAt": 1709740050
},
{
"id": 261,
"occurredAt": 1499216431,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 7.7865,
"EP002": 16516.178745,
"EP003": "2017-07-05T01:00:31.000Z"
},
"occurred_at": 1499216431,
"createdAt": 1709740050
},
{
"id": 262,
"occurredAt": 1499216449,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 705.663672,
"EP002": 0.3459,
"EP003": "2017-07-05T01:00:49.000Z"
},
"occurred_at": 1499216449,
"createdAt": 1709740050
},
{
"id": 263,
"occurredAt": 1499216449,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 0.7848,
"EP002": 1636.0961040000002,
"EP003": "2017-07-05T01:00:49.000Z"
},
"occurred_at": 1499216449,
"createdAt": 1709740050
},
{
"id": 264,
"occurredAt": 1499216449,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 1105.637283,
"EP002": 0.5427,
"EP003": "2017-07-05T01:00:49.000Z"
},
"occurred_at": 1499216449,
"createdAt": 1709740050
},
{
"id": 265,
"occurredAt": 1499216450,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 11.2973,
"EP002": 23686.145126,
"EP003": "2017-07-05T01:00:50.000Z"
},
"occurred_at": 1499216450,
"createdAt": 1709740050
},
{
"id": 266,
"occurredAt": 1499216450,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 6609.847584,
"EP002": 3.2932,
"EP003": "2017-07-05T01:00:50.000Z"
},
"occurred_at": 1499216450,
"createdAt": 1709740050
},
{
"id": 267,
"occurredAt": 1499216450,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 7.7865,
"EP002": 16516.178745,
"EP003": "2017-07-05T01:00:50.000Z"
},
"occurred_at": 1499216450,
"createdAt": 1709740050
},
{
"id": 268,
"occurredAt": 1499216451,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 3464.414688,
"EP002": 1.7184,
"EP003": "2017-07-05T01:00:51.000Z"
},
"occurred_at": 1499216451,
"createdAt": 1709740050
},
{
"id": 269,
"occurredAt": 1499216451,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 1309.50722,
"EP002": 0.6508,
"EP003": "2017-07-05T01:00:51.000Z"
},
"occurred_at": 1499216451,
"createdAt": 1709740050
},
{
"id": 270,
"occurredAt": 1499216452,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 3647.148946,
"EP002": 1.8229,
"EP003": "2017-07-05T01:00:52.000Z"
},
"occurred_at": 1499216452,
"createdAt": 1709740050
},
{
"id": 271,
"occurredAt": 1499216453,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 1.3033,
"EP002": 2697.896165,
"EP003": "2017-07-05T01:00:53.000Z"
},
"occurred_at": 1499216453,
"createdAt": 1709740050
},
{
"id": 272,
"occurredAt": 1499216454,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 15.0684,
"EP002": 31431.778296,
"EP003": "2017-07-05T01:00:54.000Z"
},
"occurred_at": 1499216454,
"createdAt": 1709740050
},
{
"id": 273,
"occurredAt": 1499216454,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 3.4968,
"EP002": 7346.462087999999,
"EP003": "2017-07-05T01:00:54.000Z"
},
"occurred_at": 1499216454,
"createdAt": 1709740050
},
{
"id": 274,
"occurredAt": 1499216485,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 3464.414688,
"EP002": 1.7184,
"EP003": "2017-07-05T01:01:25.000Z"
},
"occurred_at": 1499216485,
"createdAt": 1709740050
},
{
"id": 275,
"occurredAt": 1499216485,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 1.3033,
"EP002": 2697.896165,
"EP003": "2017-07-05T01:01:25.000Z"
},
"occurred_at": 1499216485,
"createdAt": 1709740050
},
{
"id": 276,
"occurredAt": 1499216486,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 1309.50722,
"EP002": 0.6508,
"EP003": "2017-07-05T01:01:26.000Z"
},
"occurred_at": 1499216486,
"createdAt": 1709740050
},
{
"id": 277,
"occurredAt": 1499216486,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 15.0684,
"EP002": 31431.778296,
"EP003": "2017-07-05T01:01:26.000Z"
},
"occurred_at": 1499216486,
"createdAt": 1709740050
},
{
"id": 278,
"occurredAt": 1499216486,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 3647.148946,
"EP002": 1.8229,
"EP003": "2017-07-05T01:01:26.000Z"
},
"occurred_at": 1499216486,
"createdAt": 1709740050
},
{
"id": 279,
"occurredAt": 1499216486,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 3.4968,
"EP002": 7346.462087999999,
"EP003": "2017-07-05T01:01:26.000Z"
},
"occurred_at": 1499216486,
"createdAt": 1709740050
},
{
"id": 280,
"occurredAt": 1499216486,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 575.099375,
"EP002": 0.2825,
"EP003": "2017-07-05T01:01:26.000Z"
},
"occurred_at": 1499216486,
"createdAt": 1709740050
},
{
"id": 281,
"occurredAt": 1499216487,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 7794.78384,
"EP002": 3.866,
"EP003": "2017-07-05T01:01:27.000Z"
},
"occurred_at": 1499216487,
"createdAt": 1709740050
},
{
"id": 282,
"occurredAt": 1499216488,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 51.189504,
"EP002": 0.0256,
"EP003": "2017-07-05T01:01:28.000Z"
},
"occurred_at": 1499216488,
"createdAt": 1709740050
},
{
"id": 283,
"occurredAt": 1499216489,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 5.591,
"EP002": 11665.677410000002,
"EP003": "2017-07-05T01:01:29.000Z"
},
"occurred_at": 1499216489,
"createdAt": 1709740050
},
{
"id": 284,
"occurredAt": 1499216490,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 6.8884,
"EP002": 14428.304871999999,
"EP003": "2017-07-05T01:01:30.000Z"
},
"occurred_at": 1499216490,
"createdAt": 1709740050
},
{
"id": 285,
"occurredAt": 1499216490,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 7.3891,
"EP002": 15569.942065000001,
"EP003": "2017-07-05T01:01:30.000Z"
},
"occurred_at": 1499216490,
"createdAt": 1709740050
},
{
"id": 286,
"occurredAt": 1499216818,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 1500,
"EP002": 1,
"EP003": "2017-07-05T01:06:58.000Z"
},
"occurred_at": 1499216818,
"createdAt": 1709740050
},
{
"id": 287,
"occurredAt": 1499216856,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 575.099375,
"EP002": 0.2825,
"EP003": "2017-07-05T01:07:36.000Z"
},
"occurred_at": 1499216856,
"createdAt": 1709740050
},
{
"id": 288,
"occurredAt": 1499216857,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 5.591,
"EP002": 11665.677410000002,
"EP003": "2017-07-05T01:07:37.000Z"
},
"occurred_at": 1499216857,
"createdAt": 1709740050
},
{
"id": 289,
"occurredAt": 1499216857,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 7794.78384,
"EP002": 3.866,
"EP003": "2017-07-05T01:07:37.000Z"
},
"occurred_at": 1499216857,
"createdAt": 1709740050
},
{
"id": 290,
"occurredAt": 1499216857,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 6.8884,
"EP002": 14428.304871999999,
"EP003": "2017-07-05T01:07:37.000Z"
},
"occurred_at": 1499216857,
"createdAt": 1709740050
},
{
"id": 291,
"occurredAt": 1499216857,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 51.189504,
"EP002": 0.0256,
"EP003": "2017-07-05T01:07:37.000Z"
},
"occurred_at": 1499216857,
"createdAt": 1709740050
},
{
"id": 292,
"occurredAt": 1499216857,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 7.3891,
"EP002": 15569.942065000001,
"EP003": "2017-07-05T01:07:37.000Z"
},
"occurred_at": 1499216857,
"createdAt": 1709740050
},
{
"id": 293,
"occurredAt": 1499216859,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 1860.947235,
"EP002": 0.9205,
"EP003": "2017-07-05T01:07:39.000Z"
},
"occurred_at": 1499216859,
"createdAt": 1709740050
},
{
"id": 294,
"occurredAt": 1499216859,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 1360.34768,
"EP002": 0.674,
"EP003": "2017-07-05T01:07:39.000Z"
},
"occurred_at": 1499216859,
"createdAt": 1709740050
},
{
"id": 295,
"occurredAt": 1499216860,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 5799.65931,
"EP002": 2.8781,
"EP003": "2017-07-05T01:07:40.000Z"
},
"occurred_at": 1499216860,
"createdAt": 1709740050
},
{
"id": 296,
"occurredAt": 1499216861,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 9.6522,
"EP002": 20091.247344,
"EP003": "2017-07-05T01:07:41.000Z"
},
"occurred_at": 1499216861,
"createdAt": 1709740050
},
{
"id": 297,
"occurredAt": 1499216862,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 8.6905,
"EP002": 18191.823650000002,
"EP003": "2017-07-05T01:07:42.000Z"
},
"occurred_at": 1499216862,
"createdAt": 1709740050
},
{
"id": 298,
"occurredAt": 1499216862,
"type": "SPOT_TRADE",
"eventCode": "E99999999",
"details": {
"EP001": 1.5259,
"EP002": 3213.1181479999996,
"EP003": "2017-07-05T01:07:42.000Z"
},
"occurred_at": 1499216862,
"createdAt": 1709740050
},
{
"id": 299,
"occurredAt": 1499217099,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 3204.368568,
"EP002": 0.1637,
"EP003": "2017-07-05T01:11:39.000Z"
},
"occurred_at": 1499217099,
"createdAt": 1709740050
},
{
"id": 300,
"occurredAt": 1499217099,
"type": "SPOT_TRADE_CANCEL",
"eventCode": "E99999999",
"details": {
"EP001": 1.8919,
"EP002": 38151.506749,
"EP003": "2017-07-05T01:11:39.000Z"
},
"occurred_at": 1499217099,
"createdAt": 1709740050
}
]
}
```
- 失敗的回傳
```json
{
    "powerby": "BaiFa-TideBit api 1.0.0",
    "success": false,
    "code":  "09000000",
    "message": "bad input parameter",
    "payload": null
}
```
