# DevExtreme-dxDemos

A collection of online demos showing variously scenario using DevExtreme widgets.

## DevExtreme Demos - Angular approach.

* [Base angular template with dxDrawer and dxToolbar widgets](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/angular-template-app/)
* [dxScheduler - Wrong positioning of appointment context menu when changed dynamically](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/angular-dxScheduler-positioning-context-menu/)
* [dxDrawer - place a nested drawer inside the content panel of another drawer](https://codesandbox.io/s/drawer-as-nested-component-devextreme-drawer-eonr7)

## fluent-next - theme review

* [Disabled and read-only states, live comparison](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-fluent-next-disabled-states/index.html) - 136 configurations, three columns each: enabled, disabled, legacy fluent. Light and dark.
* [Coverage sweep, every widget](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-fluent-next-disabled-states/sweep.html) - builds all 89 instantiable widgets three times over - plain, disabled, and sitting inside a disabled container - and diffs the trees element for element. It reports what did not respond to the state: nothing changed, the surface stayed, or the text greyed and the fill did not. Add `?theme=fluent-next.blue.dark` for dark.
* [The same, as measured values](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-fluent-next-disabled-states/review.html) - one static file, no library needed. A snapshot of 2 September; the live pages above are current.
* [Theme modes, every supported use](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-fluent-next-theme-modes/index.html) - both colour modes ship in one bundle and a class picks between them. Naming a mode on any element, inverting against the nearest enclosing one at any depth, widgets and overlays inside a scope, switching live, swatches, role overrides, `themes.mode(element)` - and the things that deliberately do not follow. Twelve checks run on the page itself, so a broken case is named rather than merely looking wrong.

## Icon fonts - build review

* [DXIcons before and after](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-icon-fonts-before-after/index.html) - every icon of the generic, material and fluent fonts in three versions: the IcoMoon font in main, the font built from the svg files in [PR 35825](https://github.com/DevExpress/DevExtreme/pull/35825) and the svg drawing itself, at actual size and as magnified pixels. The pixel comparison runs in the viewer's browser, so opening the page on Windows gives that platform's numbers. The page is in Russian.

## Fix validation

* [Toolbar - keyboard users lose the Tab stop (T1339832)](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxToolbar-tab-stop/index.html) - 81 scenarios run side by side on 26.2.3 and on the build with the fix (PRs 37184 and 37185): items hidden, re-rendered or shown later, toolbars in other components, React, Vue and Angular, `tabIndex: -1`, dxLookup, `allowKeyboardNavigation: false` and Enter on a CardView card. The page shows where Tab stops and the path of the focus.
* [Editors - a touch scroll that starts on the clear button clears the value (T1339553)](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-editors-clear-button-touch-scroll/index.html) - TextBox, SelectBox and DropDownBox run on two 27.1.0 builds, before and after the fix; each swipe, tap and long press on a clear button gets a verdict
* [Icon font built from svg - screenshots before and after (PR 36162)](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-icon-font-before-after/index.html) - zoomed parts of the old and new screenshot etalons with a map of the changed pixels: the "Icon set" test for four themes and the screenshots that changed the most in Material, Fluent and Fluent Next.
* [dxRangeSelector - the slider marker text leaves its marker in RTL mode (5228)](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxRangeSelector-rtl-slider-marker/index.html) - the sample from the issue runs on two 26.2.0 builds, before and after the fix: each frame creates the range selector with `rtlEnabled: true`, the buttons switch the option at runtime in both frames, and every action reports where the text of each slider marker lies against its marker.
* [dxChart - a visualRange rejected by the zoom limit leaves the chart half-rendered (T1335913)](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxChart-zoomEnd-cancel-redraw/index.html) - the live chart from the ticket runs on two 26.2.0 builds, before and after the fix: each frame zooms in past the limit, hovers the line and reports whether the drawn axis, the points and the tooltip still match the range the chart claims to show.
* [dxSpeedDialAction - the 16px right offset swallowed by the scrollbar](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxSpeedDialAction-scrollbar-offset/index.html) - the same page runs two 26.2.0 builds side by side, before and after the `m_position` fix, and measures where the button lands.

## Workarounds

* [dxChart - label overlapping per series, as Dashboard sets it](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxChart-label-overlapping-per-series/index.html) - Dashboard sets Hide or None for each series, while the chart hides overlapping labels for all panes at once. Two charts on DevExtreme 26.1.6 side by side: the left one hides labels for the whole chart as soon as one series uses Hide, the right one turns both options off and hides labels in `onDrawn` only in series set to Hide. Each chart counts the hidden labels per series; the workaround code is on the page.

## DevExtreme Demos - JQuery approach.

* [DataGrid - Export To PDF](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxDataGrid-export-to-PDF/index.html)

* [Checkbox, RadioGroup - accessibility(LightHouse)](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-radiogroup-checkbox/index.html)

* [TabPanel Tabs v.2](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-tabPanelHeader-v.2/index.html)
* [TabPanel Tabs v.3](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-tabPanelHeader-v.3/index.html)
* [TabPanel Tabs v.4](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-tabPanelHeader-v.4/index.html)
* [TabPanel Tabs v.5](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-tabPanelHeader-v.5/index.html)
* [TabPanel Tabs v.6](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-tabPanelHeader-v.6/index.html)

* [TabPanel Tabs Extra Borders in Rich Editors](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxTabpanel-reload-tabs-styles-for-spreadsheet/index.html)
* [Test Example](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/testExample/index.html)
* [Test Example_2](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/testExample2/index.html)
* [Utility for cleaning string object from Double Quotes](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/cleanFromDoubleQuotesUtils/index.html)

* [dxTooltip example with 2-way bindings](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxTooltip-jquery-example/index.html)
* [dxDrawer + dxToolbar with different settings](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxDrawer-jquery-example/index.html)
* [dxDrawer + dxToolbar with different overlays](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxDrawer-with-overlays/index.html)
* [dxDataGrid - record-grouping](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxDataGrid-record-grouping/index.html)
* [dxList in searchMode ](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxList-jquery-example/index.html)
* [dxList - Item Drag&Drop ](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxList-dragging/index.html)
* [dxAutocomplete](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-autocomplete/index.html)
* [dxList, dxTreeView, dxSelectBox, dxLookup, dxAccordion for JAWS screen reader testing](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Jaws-screen-reader-testing/index.html)
* [dxForm - NVDA screen reader testing for labels](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/NVDA-screen-reader-testing-for-form-labels/index.html)
* [dxLookup - simple and grouped](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxLookup-simple-and-group/index.html)
* [dxTreeView - manually expand hierarchical item](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxTreeView-expand-hierarchical-item/index.html)
* [dxScrollable - native strategy, overflow, simulated strategy + rtl](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxScrollable-overlow-vs-native/index.html)
* [dxScrollable - native rtl](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxScrollable-native-rtl/index.html)
* [dxScrollable - native rtl on resize](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxScrollable-resize-on-rtl/index.html)

* [dxScrollView - update the scrollbar position on scrolling its content using Tab (Native and simulated strategy)](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxScrollable-update-scrollbar-position/index.html)
* [dxScrollView - inertia and bounce improvements](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxScrollView-inertia-and-bounce/index.html)
* [dxForm - calls the screenByWidth function several times](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxForm-screenByWidth-function/index.html)
* [dxTextEditors - custom buttons (password textbox, multi-currency numberBox, advanced databox)](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxTextEditors-custom-buttons/index.html)
* [dxFileUploader - show label text in IE and Edge](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxFileUploader-label-text/index.html)
* [dxContextMenu - testing keyboard navigation on submenu items](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxContextMenu-keyboard/index.html)
* [dxMenu - testing keyboard navigation on contextMenu items](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxMenu-navigation/index.html)
* [dxMenu - hide items when using adaptivityEnabled](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxMenu-adaptiveEnabled/index.html)
* [dxTreeList - close column chouser when 'escape' key was pressed (registerKeyHandler)](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxTreeList-column-chooser/index.html)
* [dxToolbar - specified option type for button in contextMenu](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxToolbar-button-with-type/index.html)
* [dxContextMenu - positioning](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxContextMenu-positioning/index.html)
* [dxDataGrid - map zooming with local data](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxDataGrid-map-local/index.html)
* [dxDataGrid - map zooming with remote data](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxDataGrid-map-remote/index.html)
* [dxDataGrid - rowTemplate with context menu](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxDataGrid-rowtemplate-with-contextmenu/index.html)
* [dxDataGrid - default export with jQuery v.2](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/datagrid-export/default/export+jQueryV2/index.html)
* [dxPivotGrid - default export with jQuery v.2](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/pivotgrid-export/default/export+jQueryV2/index.html)
* [dxPivotGrid - default export with jQuery v.3](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/pivotgrid-export/default/export+jQueryV3/index.html)
* [dxPivotGrid - exceljs export sample](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxPivotGrid-exceljsexport/index.html)
* [dxPivotGrid - ExcelJS export sample with Totals](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxPivotGrid-exceljsexport_2/index.html)

* [dxForm - label alignment issue in 19.1(good)](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxForm-label-alignment-well/index.html)
* [dxForm - label alignment issue in 19.1(bad)](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxForm-label-alignment-bad/index.html)


## DevExtreme Export DataGrid Demos using ExcelJS library

* [DataGrid.ExcelJS CTP export - How to export only selected rows from DataGrid in Excel using the exportDataGrid function](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/datagrid-export/default/export-selected-rows/index.html)
* [DataGrid.ExcelJS CTP export - How to export images from datagrid cells](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/datagrid-export/exceljs/export-images/index.html)

## DevExtreme Demos - Knockout approach.

* [dxToolbar - show, hide toolbar buttons example](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxToolbar-repaint-knockout-example/index.html)
* [dxTabPanel - the tabPanel is nested inside another tabpanel with using varios approches with templates](https://eugeniykiyashko.github.io/DevExtreme-dxDemos/demos/Devextreme-dxTabpanel-nesting-templ/index.html)
