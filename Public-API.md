# API Paths

## Retrive all available `BioSamples`

This endpoint returns a list of all available coral `BioSamples` in the database.

### Example

```
GET /api/biosamples/
```

## Retrive all available `Observations`

This endpoint returns a list of all available `Observations` in the database.

### Example

```
GET /api/observations/
```

## Retrive Observations by BioSamples IDs

This endpoint returns a list of observations filtered by biosample identifiers.

### Example

```
GET /api/observations-by-biosamples/?biosample_ids=1,2,3
```
