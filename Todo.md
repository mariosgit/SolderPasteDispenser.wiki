# Todo

### Dispense

* dispense function (one pad)
* dispense function (all selected pads)
  * interuptable !?
* consider pad style and size
* Test row with varying dispense parameters

### UI

* board rotation
* center all (set zoom and offset to fit pcb within canvas)

### Gerber import

* more support
  * "O" pad type, is circle with hole, you may not want to dispense into the center ?
  * some gerbers have freestyle line pads ??
* more layers ?
  * board borders / cuts
* selecting a component would be cool
  * most likely not contained in gerbers
  * would be cool to integrate in KiCad's BOM view.
* check other repos https://github.com/search?l=JavaScript&q=gerber&type=Repositories 
  * SVG viewer example https://tracespace.io/view/  (drop all files at once or a zip) - nice, renders slow !
  * [3D-Gerber-Viewer](https://github.com/KentuckySolarCar/3D-Gerber-Viewer) - cool sauschnell, uses threejs ! Only simple JS.
  * [photonic-etcher](https://github.com/Andrew-Dickinson/photonic-etcher) - also cool, uses a resin printer to expose foto-paint-pcbs, uses tracespace.
  * [KiCAD's cool interactive bom](https://github.com/openscopeproject/InteractiveHtmlBom) - KiCAD's cool interactive bom, would be nice to integrate into this, but it works kindof different :(
