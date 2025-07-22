### GPX
- [ ] :sparkles: Handle GPX Data
  - [ ] Clean-up GPX file (Keep only *segments*/*trkpt* `lat`/`lng`)
  - [x] Map: display trace
  - [x] Handle on Place Create/Update
  - [ ] Trip: display trace

### Trip
- [x] :lipstick: Fix hardcoded default Trip image
- [ ] :lipstick: Make table columns resizable

### Misc
- [ ] :memo: Documentation
- [x] :bug: Update Marker image default on Category update
- [x] :zap: Make Category.image optional
- [ ] :zap: Handle Apple Plan LatLng format: `xx,xxxx° ?, yy,yyyy° ?`
- [x] :zap: Toggle Place.image. Show Category.image by default for performance/network

### Framework
- [ ] :zap: Auth provider: `oidc`, `basic`
- [x] :zap: Docker `config.yml` volume bind
- [ ] :sparkles: Option to specify custom tiles in settings
- [ ] maplibre-gl migration