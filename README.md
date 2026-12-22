# PB Viewer

**https://pomadaboy.github.io/pb-viewer**

IFC files and Revit exports in one 3D scene, in the browser.

- **Opens** IFC2x3, IFC4 and IFC4.3 files (.ifc) and the pages and models of the Export 3D
  HTML button for Revit (.html, .glb), several at once. Each file goes where its survey
  coordinates put it, and can be moved by hand.
- **Nothing is uploaded.** Files are read on your device by the page itself.
- **Offline.** After the first visit the app opens with no internet, and the browser can
  install it. With internet it always opens the newest build. **Download offline copy** on its
  start screen saves it as one .html file that works from a disk, a USB stick or an email;
  opened with internet, that copy says when a newer one is out and saves it over itself.
  `version.json` holds the newest build's name, for those copies to compare.
- **Save file** writes the scene, its views, colours and cuts into one .html file that opens
  anywhere, also on a phone, without the original files.
- Filter, colour by any parameter, quantities with Excel export, measure, cut, explode, the
  model tree, IFC property and quantity sets, IFC 4.3 alignments with stations.

This repository holds the built app only. It is built from
[PomadaTools/ThreeExport/viewer](https://github.com/PomadaBoy/PomadaTools/tree/main/ThreeExport/viewer)
(`node build.mjs` writes `dist/pb-viewer`), where its documentation and tests are.
What is done and what comes next: [the roadmap](https://github.com/PomadaBoy/PomadaTools/blob/main/ThreeExport/ROADMAP.md).

The page carries three.js, three-mesh-bvh and meshoptimizer (MIT) and web-ifc (MPL-2.0,
used unchanged): see [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
