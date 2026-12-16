# Changelog

## 22.1.0
Upgrade to Angular.io 22.3.3.

## 22.0.0
Support for Angular.io 22.

## 21.1.0
- Feature: add `[leafletMarkerClusterGroup]` input to accept a pre-created `MarkerClusterGroup`, enabling sub-plugins such as `leaflet.markercluster.layersupport` and `leaflet.markercluster.freezable` (closes #42)
- Fix: add `ngOnDestroy` — directive-created groups are now removed from the map when the directive is destroyed

## 21.0.1
- Fix: guard against null/undefined input in `setData` to prevent crash when bound marker data is initially undefined
- Docs: add missing import statements to `markerClusterReady` usage example
- Docs: add Troubleshooting section for `L.markerClusterGroup is not a function` (esbuild/Angular 17+ interop)
- CI: replace Travis CI with GitHub Actions

## 21.0.0
- Angular 21

## 20.0.0
- Angular 20

## 19.0.0
- Angular 19

## 18.0.0
- Angular 18
- This is the last version of this package that will be published under the @asymmetrik namespace.
- This and future versions will be released under the @bluehalo namespace.

## 17.0.0
- Angular 17

## 16.0.0
- Angular 16

## 15.0.0
- Angular 15

## 14.0.0
- Angular 14

## 13.0.0
- Angular 13

## 5.0.0
- Angular 10

## 4.0.0
- Angular 9

## 3.0.0
- Angular 8

### 2.1.0
- Firing the markercluster ready event after the marker cluster group is added to the map.

## 2.0.0
- Angular 7
- Purely npm build
- Started using the HtmlWebpackPlugin to generate the index.html file in the dist dir, so you don't need to add `/src/demo` to the end of the URL to hit the demo.

