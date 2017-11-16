Term filter

```
{
	"query": {
		"term": {
			"facility_slug": "north-east-medical-services-201505"
		}
	}
}
```

Can also do nested stuff if it's not a nested field, using e.g. "subobject.facility_slug"

Multiple term filters

```
{
	"query": {
		"bool": {
			"should": [
				{
					"term": {
						"facility_slug": "north-east-medical-services-201505"
					}
				},
				{
					"term": {
						"insurance_slug": "payer-health-net"
					}
				}
			]
		}
	}
}
```


* Use "sense" chrome plugin to interactively test queries. (POSTMAN with POST request, headers, raw json type)