["A beginners guide to bitmaps"](http://paulbourke.net/dataformats/bitmaps/)

["Fotorealistyczny rendering w MentalRay"](http://www.forum3d.pl/f3dwork.php?md=sa&id=22&pg=32)

h1. Kolory

* **RGB8** - RGB gdzie każdy kolor reprezentowany jest przez 8-bitów czyli przyjmuje wartośc [0-255]
* **RGBF** - RGB + Filter, RGB z dodanym filtrem przezroczystości


h1. Typy plików

* **EXR** - otwarty format zapisu obrazów HDR. Piksele reprezentowane są przez 16-bitowe (half format) lub 32-bitowe liczby zmiennopozycyjne. http://www.openexr.com/

h1. Renderery
* **LuxRender** - [LuxRender wiki](http://www.luxrender.net/wiki/Main_Page)

* **Mental Ray** - renderer produkcyjnej jakości obecnie rozwijany przez Nvidię, wspiera rozpraszanie po farmach renderingowych. Jest zintegrowany z AutoCAD, Revit, 3ds Max, Maya, Softimage, Catia, Creo, Cinema 4D, FreeForm, Domus 3d, Visoft. Może być też zakupiony w wersji Standalone.  Dane mogą być dostarczona poprzez API lub pliki sceny .mi. 
"(...) the mental ray renderer renders rectangular blocks called buckets. The order in which the buckets are rendered can vary, depending on the method you choose. By default, mental ray uses the Hilbert method, which picks the next bucket to render based on the cost of switching to the next one. Because objects can be discarded from the memory to render other objects, it’s important to avoid having to reload the same object multiple times."

    [Mental Ray File Formats](http://knowledge.autodesk.com/support/3ds-max/learn-explore/caas/CloudHelp/cloudhelp/2015/ENU/3DSMax/files/GUID-A95F7259-3C2A-4F3B-8FBE-AD3E6E7CFEA7-htm.html)

    [Mental Ray Documentation](http://docs.autodesk.com/MENTALRAY/2015/ENU/mental-ray-help/)

    [Mental Ray Integration Manual](http://docs.autodesk.com/MENTALRAY/2015/ENU/mental-ray-help/files/integration/index.html)
    [Mental Ray Scene Description Language](http://docs.autodesk.com/MENTALRAY/2015/ENU/mental-ray-help/files/manual/chapter2.html)

* **PBRT**
* **V-Ray** - renderer produkcyjnej klasy rozwijany przez Chaos Group. Jest zintegrowany z 3ds Max, Maya, Cinema 4D, Softimage, Sketchup, Blender i Rhinoceros 3D, Clara.io.

h1. Programy

* **Blender**
* **3DS MAX** - posiada specjalny język skryptowy MAXScript. Do tego dołączone jest API Pythonowe oraz zewnętrzne SDK pozwalające na tworzenie nowych pluginów (pisanych w C++, jest dodatkowy wizard do rozpoczynania projektów pod visual studio). Pluginy zwykle instaluje się poprzez dorzucenie nowych dll-ek do katalogu z pluginami.

    [3DS MAX Python API](http://help.autodesk.com/view/3DSMAX/2015/ENU/?  guid=__files_GUID_91CB6C3E_A9FB_4DC0_AEDA_03E4D68272A8_htm)

    [3DS MAX C++ API](http://help.autodesk.com/view/3DSMAX/2015/ENU/?guid=__cpp_ref_class_renderer_html)

    [Command-Line Rendering](http://help.autodesk.com/view/3DSMAX/2015/ENU/?guid=GUID-B30BA517-B3C1-4D7C-AFB6-B220C2EDC529)

    ["Mental Ray Renderer class](http://help.autodesk.com/view/3DSMAX/2015/ENU/?guid=__files_GUID_EE96053B_6E67_4578_B1C7_2738CF47C5B1_htm)

    ["Mental Ray Renderer"](http://help.autodesk.com/view/3DSMAX/2015/ENU/?guid=GUID-484B095B-1229-4CB9-BC53-952AC40F67C2)

h1. Pojęcia

* **Approximation** - w Mental Rayu podział obiektu na trójkąty. 
* **Pass** - pojedyncza część zadania renderowania, np. cienie, światła odbicia. Wszystkie zabrane razem tworzą pełną scenę. Czasami używane zamiennie z "layer". [Pass Types](http://3drender.com/light/compositing/index.html)
* **Phenomen** - w Mental Ray-u grupa współpracujących ze sobą shaderów. 
* **Shader** - w Mental Ray-u pluginy, dołączane dynamiczne biblioteki (DLL, DSO). Wywoływane są oddzielnie na różnych etapach renderowania sceny i odpowiadają za inne jej elementy, np. material, texture, photon, light, lens, volume.
