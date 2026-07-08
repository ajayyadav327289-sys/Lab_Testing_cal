# HYPHEN QA LAB - API Documentation

## RESTful API Reference

Version: 1.0.0

Base URL: `https://qalab.hyphencable.com/api`

---

## Table of Contents

1. [Authentication](#authentication)
2. [Health Check](#health-check)
3. [Samples API](#samples-api)
4. [Test Reports API](#test-reports-api)
5. [Equipment API](#equipment-api)
6. [Raw Material Tests API](#raw-material-tests-api)
7. [NCR API](#ncr-api)
8. [Error Handling](#error-handling)
9. [Rate Limiting](#rate-limiting)

---

## Authentication

**Current Version**: No authentication required (internal use only)

**Future Versions**: Will implement JWT-based authentication

---

## Health Check

### GET /api/health

Check API and database health status.

**Response**
```json
{
  "status": "ok",
  "timestamp": "2026-01-15T10:30:00Z",
  "database": "connected"
}
```

**Status Codes**
- `200 OK`: System healthy
- `503 Service Unavailable`: System unhealthy

---

## Samples API

### GET /api/samples

Get all samples.

**Query Parameters**
- `type` (optional): Filter by sample type (`raw_material` or `finished_goods`)
- `status` (optional): Filter by status (`pending`, `tested`, `passed`, `failed`)
- `limit` (optional): Number of results (default: 100)
- `offset` (optional): Pagination offset (default: 0)

**Example Request**
```bash
GET /api/samples?type=finished_goods&status=pending
```

**Response**
```json
[
  {
    "id": 1,
    "sampleNumber": "SM-2026-001",
    "sampleType": "finished_goods",
    "materialType": "PVC Cable",
    "customerName": "ABC Company",
    "batchNumber": "BATCH-001",
    "drumNumber": "DRUM-001",
    "dateReceived": "2026-01-15T00:00:00Z",
    "status": "pending",
    "remarks": "Priority testing required",
    "createdAt": "2026-01-15T10:00:00Z"
  }
]
```

**Status Codes**
- `200 OK`: Success
- `500 Internal Server Error`: Database error

---

### POST /api/samples

Create a new sample.

**Request Body**
```json
{
  "sampleNumber": "SM-2026-002",
  "sampleType": "raw_material",
  "materialType": "Copper Wire",
  "customerName": "XYZ Suppliers",
  "batchNumber": "BATCH-002",
  "drumNumber": "DRUM-002",
  "dateReceived": "2026-01-15",
  "status": "pending",
  "remarks": "Urgent testing"
}
```

**Response**
```json
{
  "id": 2,
  "sampleNumber": "SM-2026-002",
  "sampleType": "raw_material",
  "materialType": "Copper Wire",
  "customerName": "XYZ Suppliers",
  "batchNumber": "BATCH-002",
  "drumNumber": "DRUM-002",
  "dateReceived": "2026-01-15T00:00:00Z",
  "status": "pending",
  "remarks": "Urgent testing",
  "createdAt": "2026-01-15T10:30:00Z"
}
```

**Status Codes**
- `201 Created`: Sample created successfully
- `400 Bad Request`: Invalid request body
- `409 Conflict`: Sample number already exists
- `500 Internal Server Error`: Database error

---

## Test Reports API

### GET /api/test-reports

Get all test reports.

**Query Parameters**
- `bisLicence` (optional): Filter by BIS standard
- `finalResult` (optional): Filter by result (`PASS` or `FAIL`)
- `customerName` (optional): Filter by customer
- `startDate` (optional): Filter from date (ISO 8601)
- `endDate` (optional): Filter to date (ISO 8601)
- `limit` (optional): Number of results (default: 100)
- `offset` (optional): Pagination offset (default: 0)

**Example Request**
```bash
GET /api/test-reports?bisLicence=IS 694&finalResult=PASS
```

**Response**
```json
[
  {
    "id": 1,
    "reportNumber": "TR-2026-001",
    "sampleId": 1,
    "cableType": "PVC Cable",
    "cableSize": "1.5 sq mm",
    "bisLicence": "IS 694",
    "customerName": "ABC Company",
    "projectName": "Project Alpha",
    "batchNumber": "BATCH-001",
    "drumNumber": "DRUM-001",
    "testData": {
      "conductorResistance": {
        "measured": 12.1,
        "standard": 12.2,
        "result": "PASS"
      },
      "insulationResistance": {
        "measured": 500,
        "standard": 100,
        "result": "PASS"
      }
    },
    "finalResult": "PASS",
    "testedBy": "John Doe",
    "approvedBy": "Jane Smith",
    "testDate": "2026-01-15T14:00:00Z",
    "remarks": "All tests passed",
    "createdAt": "2026-01-15T14:30:00Z"
  }
]
```

**Status Codes**
- `200 OK`: Success
- `500 Internal Server Error`: Database error

---

### POST /api/test-reports

Create a new test report.

**Request Body**
```json
{
  "reportNumber": "TR-2026-002",
  "sampleId": 2,
  "cableType": "XLPE Cable",
  "cableSize": "2.5 sq mm",
  "bisLicence": "IS 7098",
  "customerName": "XYZ Company",
  "projectName": "Project Beta",
  "batchNumber": "BATCH-002",
  "drumNumber": "DRUM-002",
  "testData": {
    "conductorResistance": {
      "measured": 7.41,
      "standard": 7.98,
      "result": "PASS"
    },
    "hotSetTest": {
      "measured": 175,
      "standard": 200,
      "result": "PASS"
    }
  },
  "finalResult": "PASS",
  "testedBy": "John Doe",
  "approvedBy": "Jane Smith",
  "testDate": "2026-01-15",
  "remarks": "Excellent quality"
}
```

**Response**
```json
{
  "id": 2,
  "reportNumber": "TR-2026-002",
  ...
  "createdAt": "2026-01-15T15:00:00Z"
}
```

**Status Codes**
- `201 Created`: Report created successfully
- `400 Bad Request`: Invalid request body
- `404 Not Found`: Sample not found
- `409 Conflict`: Report number already exists
- `500 Internal Server Error`: Database error

---

## Equipment API

### GET /api/equipment

Get all equipment.

**Query Parameters**
- `status` (optional): Filter by status (`active`, `due`, `overdue`)
- `limit` (optional): Number of results (default: 100)
- `offset` (optional): Pagination offset (default: 0)

**Example Request**
```bash
GET /api/equipment?status=due
```

**Response**
```json
[
  {
    "id": 1,
    "equipmentName": "High Voltage Tester",
    "serialNumber": "HVT-001",
    "calibrationDate": "2025-12-01T00:00:00Z",
    "nextDueDate": "2026-02-01T00:00:00Z",
    "status": "due",
    "remarks": "Annual calibration due",
    "createdAt": "2025-12-01T10:00:00Z",
    "updatedAt": "2025-12-01T10:00:00Z"
  }
]
```

**Status Codes**
- `200 OK`: Success
- `500 Internal Server Error`: Database error

---

### POST /api/equipment

Add new equipment.

**Request Body**
```json
{
  "equipmentName": "Tensile Testing Machine",
  "serialNumber": "TTM-001",
  "calibrationDate": "2026-01-15",
  "nextDueDate": "2027-01-15",
  "status": "active",
  "remarks": "Newly calibrated"
}
```

**Response**
```json
{
  "id": 2,
  "equipmentName": "Tensile Testing Machine",
  "serialNumber": "TTM-001",
  "calibrationDate": "2026-01-15T00:00:00Z",
  "nextDueDate": "2027-01-15T00:00:00Z",
  "status": "active",
  "remarks": "Newly calibrated",
  "createdAt": "2026-01-15T11:00:00Z",
  "updatedAt": "2026-01-15T11:00:00Z"
}
```

**Status Codes**
- `201 Created`: Equipment added successfully
- `400 Bad Request`: Invalid request body
- `409 Conflict`: Serial number already exists
- `500 Internal Server Error`: Database error

---

## Raw Material Tests API

### GET /api/raw-material-tests

Get all raw material tests.

**Query Parameters**
- `materialType` (optional): Filter by material type
- `result` (optional): Filter by result (`PASS` or `FAIL`)
- `limit` (optional): Number of results (default: 100)
- `offset` (optional): Pagination offset (default: 0)

**Response**
```json
[
  {
    "id": 1,
    "sampleId": 3,
    "materialType": "Copper Wire",
    "testData": {
      "diameter": {
        "measured": 1.52,
        "standard": 1.50,
        "tolerance": 0.05,
        "result": "PASS"
      },
      "conductivity": {
        "measured": 58.5,
        "standard": 58.0,
        "result": "PASS"
      }
    },
    "result": "PASS",
    "testedBy": "John Doe",
    "testDate": "2026-01-15T12:00:00Z",
    "remarks": "Good quality copper",
    "createdAt": "2026-01-15T12:30:00Z"
  }
]
```

---

## NCR API

### GET /api/ncr

Get all NCR records.

**Query Parameters**
- `status` (optional): Filter by status (`open` or `closed`)
- `severity` (optional): Filter by severity (`critical`, `major`, `minor`)
- `limit` (optional): Number of results (default: 100)
- `offset` (optional): Pagination offset (default: 0)

**Response**
```json
[
  {
    "id": 1,
    "ncrNumber": "NCR-2026-001",
    "sampleId": 4,
    "customerName": "ABC Company",
    "issueDescription": "Insulation thickness below minimum",
    "severity": "major",
    "status": "open",
    "actionTaken": "Investigating supplier",
    "closedDate": null,
    "createdAt": "2026-01-15T16:00:00Z"
  }
]
```

---

### POST /api/ncr

Create new NCR.

**Request Body**
```json
{
  "ncrNumber": "NCR-2026-002",
  "sampleId": 5,
  "customerName": "XYZ Company",
  "issueDescription": "Cable diameter out of specification",
  "severity": "minor",
  "status": "open",
  "actionTaken": "Reviewing production parameters"
}
```

**Response**
```json
{
  "id": 2,
  "ncrNumber": "NCR-2026-002",
  ...
  "createdAt": "2026-01-15T16:30:00Z"
}
```

---

## Error Handling

All API errors follow this format:

```json
{
  "error": "Error message",
  "code": "ERROR_CODE",
  "details": {
    "field": "Additional information"
  }
}
```

### Error Codes

- `VALIDATION_ERROR`: Request validation failed
- `NOT_FOUND`: Resource not found
- `DUPLICATE_ENTRY`: Unique constraint violation
- `DATABASE_ERROR`: Database operation failed
- `INTERNAL_ERROR`: Internal server error

### Status Codes

- `200 OK`: Request successful
- `201 Created`: Resource created
- `400 Bad Request`: Invalid request
- `404 Not Found`: Resource not found
- `409 Conflict`: Duplicate entry
- `500 Internal Server Error`: Server error
- `503 Service Unavailable`: Service unavailable

---

## Rate Limiting

**Current Version**: No rate limiting

**Future Versions**: 
- 100 requests per minute per IP
- 1000 requests per hour per IP

Headers in future versions:
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1642248000
```

---

## Examples

### cURL Examples

**Get all samples**
```bash
curl -X GET https://qalab.hyphencable.com/api/samples
```

**Create new sample**
```bash
curl -X POST https://qalab.hyphencable.com/api/samples \
  -H "Content-Type: application/json" \
  -d '{
    "sampleNumber": "SM-2026-003",
    "sampleType": "finished_goods",
    "materialType": "PVC Cable",
    "customerName": "Test Company",
    "batchNumber": "BATCH-003",
    "drumNumber": "DRUM-003",
    "dateReceived": "2026-01-15",
    "status": "pending",
    "remarks": "Test sample"
  }'
```

**Get test reports with filters**
```bash
curl -X GET "https://qalab.hyphencable.com/api/test-reports?bisLicence=IS%20694&finalResult=PASS"
```

### JavaScript Examples

**Using Fetch API**
```javascript
// Get all samples
async function getSamples() {
  const response = await fetch('/api/samples');
  const samples = await response.json();
  return samples;
}

// Create new sample
async function createSample(sampleData) {
  const response = await fetch('/api/samples', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(sampleData),
  });
  
  if (!response.ok) {
    throw new Error('Failed to create sample');
  }
  
  const newSample = await response.json();
  return newSample;
}
```

### Python Examples

**Using requests library**
```python
import requests

# Get all samples
response = requests.get('https://qalab.hyphencable.com/api/samples')
samples = response.json()

# Create new sample
sample_data = {
    "sampleNumber": "SM-2026-004",
    "sampleType": "raw_material",
    "materialType": "Copper Rod",
    "customerName": "Supplier XYZ",
    "batchNumber": "BATCH-004",
    "drumNumber": "DRUM-004",
    "dateReceived": "2026-01-15",
    "status": "pending",
    "remarks": "Standard inspection"
}

response = requests.post(
    'https://qalab.hyphencable.com/api/samples',
    json=sample_data
)

new_sample = response.json()
```

---

## Webhooks (Future)

**Coming in v1.1.0**

Webhook events:
- `sample.created`
- `sample.updated`
- `report.generated`
- `equipment.calibration_due`
- `ncr.created`
- `ncr.closed`

---

## Changelog

### v1.0.0 (2026-01-15)
- Initial API release
- Samples endpoint
- Test Reports endpoint
- Equipment endpoint
- Health check endpoint

---

## Support

For API support:
- **Email**: api-support@hyphencable.com
- **Documentation**: https://docs.qalab.hyphencable.com
- **Status**: https://status.qalab.hyphencable.com

---

**HYPHEN CABLE INDUSTRIES PVT. LTD.**

© 2026 All Rights Reserved
