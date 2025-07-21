### GPX
- [ ] :sparkles: Handle GPX Data
  - [ ] Clean-up GPX file (Keep only *segments*/*trkpt* `lat`/`lng`)
  - [x] Map: display trace
  - [x] Handle on Place Create/Update
  - [ ] Trip: display trace

### Trip
- [x] :sparkles: Trip routing on ~hover~ day click
- [x] :sparkles: Trip Constraints status panel (TODO Panel-style)
- [x] :sparkles: Trip.archived feature
- [ ] :lipstick: Fix hardcoded default Trip image
- [x] :lipstick: Hover buttons on trip's days not showing in mobile
- [x] :lipstick: Trip manage places: sort by names
- [x] :bug: Update Trip price on day item creation
- [x] :lipstick: Collapsible panels
- [ ] :lipstick: Make table columns resizable

### Misc
- [ ] :memo: Documentation
- [x] :sparkles: Show help on inputs to indicate the hidden features
- [ ] :bug: Update Marker image default on Category update
- [ ] :zap: Make Category.image optional
- [x] :zap: Handle DMS/DM/DD formats for LatLNg parser
- [x] :zap: Handle Apple Plan LatLng format: `xx,xxxx° ?, yy,yyyy° ?`
- [ ] :lipstick: price: restrict to positive number

### Framework
- [ ] :zap: Auth provider: `oidc`, `basic`
- [ ] :zap: Docker `config.yml` entrypoint.sh
- [x] :lipstick: Option to set map tiles in chosen language (currently displays language and alphabet of the viewed country)
- [ ] :sparkles: Option to specify custom tiles in settings
- [ ] maplibre-gl migration