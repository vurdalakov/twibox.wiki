# REST API

## Image adjustment

Possible adjustments:
* `contrast`

### Change image adjustment value

```
PUT /api/adjustment/{adjustmentName}
```

Required parameters:
* `value` - absolute value
* `diff` - difference (can be positive or negative)
