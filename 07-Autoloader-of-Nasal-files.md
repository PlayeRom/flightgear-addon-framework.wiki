If you add new `.nas` files to the project, you don't need to modify anything – `/framework/nasal/AutoLoader.nas` will automatically detect and load them when the add-on restarts. However, keep in mind:

1. Other Nasal files can be placed in the root of your add-ons `/` or in a `/nasal` subdirectory.
2. Any additional subdirectories for Nasal must be located inside `/nasal` directory.
3. All Nasal files must use the `.nas` extension, otherwise they won't be recognized.
4. Canvas widget files must be placed in the `Widgets` directory inside somewhere `/nasal` directory; all files there are automatically loaded into the `canvas` namespace.
5. Custom MapStructure layer files (`*.lcontroller.nas`, `*.symbol.nas`, `*.scontroller.nas`, `*.controller.nas`, `*.overlay.nas`) must be placed in the `nasal/Canvas/MapStructure` directory, and the autoloader will automatically load them into FlightGear's MapStructure.
6. Placing new Nasal files in the `/framework` directory is possible, but is strongly discouraged, as it will make updating the Framework more difficult and will break the separation of the Framework from your add-on files.

The file structure of your add-on should be as follows:

```text
your-addon/
|── framework/    (the entire Framework project)
|   |── nasal/
|   |── addon-main.nas
|   └── etc...
|── nasal/    (your all additional Nasal files)
|   |── Canvas/    (put all Canvas related files here)
|   |   |── MapStructure (your map layout files loaded into canvas MapStructure)
|   |   |   └── MY_APS.lcontroller.nas
|   |   |── Widgets/    (all Canvas widget files - `canvas` namespace)
|   |   |   |── Styles/
|   |   |   |   └── SomeWidgetView.nas
|   |   |   └── SomeWidget.nas
|   |   |── AboutDialog.nas
|   |   └── MainDialog.nas
|   └── SomeLogic.nas    (non-Canvas related)
|── tests
|   └── SomeUnitTests.nut
|── addon-config.xml
|── addon-main.nas
|── addon-menubar-items.xml
└── addon-metadata.xml
```