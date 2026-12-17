# Price Check reference prices

Weekly grocery reference prices for the six USDA mainland regions of the US, published for the MyMeat iOS app (CheckMyMeat on the App Store).
The site also hosts the app's [support](https://checkmymeat.cdelaszlo.com/support/) and
[privacy policy](https://checkmymeat.cdelaszlo.com/privacy/) pages.
Generated automatically every Saturday; don't edit by hand.

**Files:** `v1/regions/<region>.json`, one per region: `northeast`, `southeast`, `midwest`, `southcentral`,
`southwest`, `northwest` (e.g. [`v1/regions/midwest.json`](https://checkmymeat.cdelaszlo.com/v1/regions/midwest.json)).
[`v1/baseline-prices.json`](https://checkmymeat.cdelaszlo.com/v1/baseline-prices.json) is the Northeast file, kept for
app versions from before regions.

## Sources
- **USDA AMS** weekly grocery store feature activity reports (advertised sale prices, by
  region), via the [MyMarketNews API](https://mymarketnews.ams.usda.gov/). Rolling 12 weeks.
- **U.S. Bureau of Labor Statistics** average retail prices (regular prices, by BLS
  region: Northeast, Midwest, South (for Southeast and South Central), West (for Southwest and Northwest)). Latest 3 months.

Both are U.S. government works in the public domain. This project is not affiliated with or
endorsed by USDA or BLS.

## Format
- Prices are **strings** (`"24.99"`), to keep exact decimal values.
- Dates are calendar days (`yyyy-MM-dd`).
- **`v1/` only ever gains fields.** A change that would break existing app versions goes in a
  new `v2/` folder, published alongside `v1/` until old versions are gone.
