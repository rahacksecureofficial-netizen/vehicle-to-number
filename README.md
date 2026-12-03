# Vehicle to Number API

Lookup mobile number registered against an Indian vehicle registration number via Parivahan.

## Usage

```
GET /api?rc=MH12DE1433
```

## Response

```json
{
  "success": true,
  "vehicle": "MH12DE1433",
  "mobile": "9XXXXXXXXX",
  "chassis_last5": "XXXXX",
  "chassis_full": "...",
  "chassis_source": "AdvAPI",
  "Owner": "@FizzaGirl",
  "Developer": "@FizzaGirl",
  "Channel": "@BUILDAPIS"
}
```

## Deployment

Hosted on Vercel. Python 3.12 serverless functions.
