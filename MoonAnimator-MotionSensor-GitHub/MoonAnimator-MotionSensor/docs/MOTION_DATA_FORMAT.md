# Motion data JSON format

The importer reads a JSON object with a `duration` number and a `keyframes` array.

Each keyframe contains:
- `time`: time in seconds.
- `motors`: a dictionary keyed by `Motor6D.Name`.
- Each motor value must be an array of exactly 12 numeric values in the order returned by `CFrame:GetComponents()`.

Example:

```json
{
  "duration": 1,
  "keyframes": [
    {
      "time": 0,
      "motors": {
        "RightShoulder": [1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0]
      }
    }
  ]
}
```

The example represents an identity CFrame for `RightShoulder`; it is only a format demonstration, not a meaningful captured movement.

## Important

- The motor names must match joints found on the selected rig.
- This prototype does not validate a complete rig mapping or perform automatic retargeting.
- Video decoding, landmark detection, and pose estimation are outside this plugin and must be handled by an external processor.
