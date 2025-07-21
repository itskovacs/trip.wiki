### GPX
- [ ] :sparkles: Handle GPX Data
  - [ ] Clean-up GPX file (Keep only *segments*/*trkpt* `lat`/`lng`)
  - [x] Map: display trace
  - [x] Handle on Place Create/Update
  - [ ] Trip: display trace

### Trip
- [ ] :lipstick: Fix hardcoded default Trip image
- [ ] :lipstick: Make table columns resizable

### Misc
- [ ] :memo: Documentation
- [ ] :bug: Update Marker image default on Category update
- [ ] :zap: Make Category.image optional
- [ ] :zap: Handle Apple Plan LatLng format: `xx,xxxx° ?, yy,yyyy° ?`
- [ ] :lipstick: price: restrict to positive number
- [ ] :zap: Toggle Place.image. Show Category.image by default for performance/network

### Framework
- [ ] :zap: Auth provider: `oidc`, `basic`
- [ ] :zap: Docker `config.yml` entrypoint.sh
- [ ] :sparkles: Option to specify custom tiles in settings
- [ ] maplibre-gl migration