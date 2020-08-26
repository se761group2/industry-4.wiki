## Frontend Models

### Model Typescript interfaces
```
Machine: {
  id: String,
  healthStatus: Status,
  name: String,
  sensors: Sensor[]
}
```

```
Status: enum { 
 Nominal,
 Moderate,
 Critical
}
```

```
Sensor: {
  id: String,
  name: String,
  signals: Signal[]
}
```

```
Signal: {
  unit: <to be determined>,
  
  
```

```
ValueTimestamp: {
  time: Date,
  
```

### Required state or props for frontend components

These are semantically equivalent to typescript interfaces, but don't necessarily describe state or props - just all the properties that would be required to render a component

#### Machines Overview page:
```
{
   machines: Machine[]
}
```

#### Sensors page for a particular machine
```
{
  sensors: Sensor[]
}
