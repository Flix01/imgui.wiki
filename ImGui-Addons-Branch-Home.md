# **ImGui Addons Branch**

### What is "ImGui Addons" ?
It's a fork of **"Dear ImGui"** (the original repository is hosted here: https://github.com/ocornut/imgui).

It's a collection of "extra imgui widgets" together with an automatic way of "binding" ImGui to a specific openGL library (**glfw**, **SDL2**, **glut** and **WinAPI**), or to the **Direct3D9** library, so that a single "main.cpp" file can be used for all of them.

**"ImGui Addons Branch"** is hosted here: https://github.com/Flix01/imgui/tree/2015-10-Addons.

"ImGui Addons" **does NOT modify** the original ImGui library **in any way** (i.e. imgui.cpp, imgui_draw.cpp and imgui_demo.cpp are untouched); it just adds:
*  the "addons" subfolder.
*  the two files "imgui_user.h" and "imgui_user.inl" (in the base ImGui folder).
*  (optional) the "examples/addons_examples" subfolder.

Currently the extra imgui widgets that are available are:
*  _imguistyleserializer_: 	to load and save ImGuiStyle from/to file.
*  _imguifilesystem_:			this addon provides: chooseFileDialog, chooseFolderDialog, saveFileDialog
							together with plenty of handy methods to perform file system operations and
							an experimental support for browsing inside zip files (through an additional definition).
*  _imguidatechooser_:		a combobox-like datechooser.
*  _imguilistview_:			a list view widget with a lot of optional features (setting its height, row sorting through column header clicking, cell editing).
*  _imguitoolbar_:			a very flexible imagebutton-bar that can be used inside ImGui Windows (with dynamic layout) and outside (docked at the sides of the screen).
*  _imguipanelmanager_:		a mini dock panel layout. Basically it uses imguitoolbar and optionally assigns an ImGui Window to some buttons. Please see main2.cpp for an extensive example on how to use it.
*  _imguitabwindow_:		contains ImGui::TabWindow, a self-partitioning ImGui::Window with TabLabels that can be dragged around (it's used in the central window of main2.cpp) and ImGui::TabLabels(...)/ImGui::TabLabelsVertical(...) that can be used as a general tab control in common windows.
* _imguidock_:                  Lumix Engine's docking system [from: https://github.com/nem0/LumixEngine/blob/master/src/editor/imgui/imgui_dock.h].
*  _imguivariouscontrols_: a series of minor widgets, such as: _ProgressBar_, _PopupMenuSimple_ (a fast, single column, scrollable, popup menu), _PopupMenu_ (a single column menu with image entries), _ColorChooser_ and _ColorCombo_ (based on the code from: [https://github.com/benoitjacquier/imgui](https://github.com/benoitjacquier/imgui)), _InputTextMultilineWithHorizontalScrolling_ (based on the code by Roflraging, https://github.com/ocornut/imgui/issues/383), _ImageButtonWithText_ and _ImageWithZoomAndPan_, the _ImageAnimation_ struct (that can be used to display animated images or animated buttons from frames in a texture or from a .gif image), _TreeView_ (a generic tree control), and many others.
*  _imguinodegrapheditor_:	Based on the code posted by Omar, the creator of ImGui.

And in addition:
*  _imguistring_:				This file contains some classes that can be used to replace some STL classes, such as ImString and ImVectorEx<...> (but they do not support iterators).
*  _imguihelper_:				Currently it contains: OpenWithDefaultApplication(...), that should work with urls, folders and files, two serialization helper classes (mainly for internal usage, to provide serialization support to other addons) in a dedicated ImGuiHelper namespace and two optional Gz decompression helper methods (that require the zlib library) that can be used to load .ttf.gz fonts.
*  _imguicodeeditor_:				WIP (UNUSABLE NOW): this is an attempt to develop a code editor using ImGui only (without direct STL support). However, developing such a control is a huge challange, and I'm not sure when and if it will eventually be functional. An experimental cut-down version of this editor is available in the form of the function: ImGui::InputTextWithSyntaxHighlighting(...).


Tip: every single imgui "widget" addon listed above can be excluded by defining at the project level something like: NO_IMGUIFILESYSTEM, etc (and the first demo, main.cpp, should always compile).

And furthermore there's a new kind of imgui addons, called "yes addons", that must be explicitly enabled using a definition (e.g. YES_IMGUISDF). Currently they are: _imguipdfviewer_, _imguisdf_, _imguisoloud_, _imguitinyfiledialogs_, _imguisqlite3_, _imguifreetype_, _imguiminigames_ and _imguiimageeditor_.

## **Further info**
Further info about the ImGui Addons Branch, together with two demos (that are additionally available precompiled to html), can be found in the ImGui Addons Branch repository (see:  [examples/addons_examples/README_FIRST.txt](https://github.com/Flix01/imgui/tree/2015-10-Addons/examples/addons_examples/README_FIRST.txt)).

## **Live demos**
[Demo1](https://rawgit.com/Flix01/imgui/2015-10-Addons/examples/addons_examples/html/main.html)    (with most of the addon widgets described above).

[Demo2](https://rawgit.com/Flix01/imgui/2015-10-Addons/examples/addons_examples/html/main2.html)    (test demo of imguipanelmanager and imguitabwindow, with a custom font).

[Demo3](https://rawgit.com/Flix01/imgui/2015-10-Addons/examples/addons_examples/html/main3.html)    (development playground for the imguicodeeditor control [WIP: UNUSABLE!]).

## **Screenshots**
[[https://github.com/Flix01/imgui/wiki/addons_branch_images/imguifilesystem-nq8.png]]
[[https://github.com/Flix01/imgui/wiki/addons_branch_images/imguistyleserializer-nq8.png]]
[[https://github.com/Flix01/imgui/wiki/addons_branch_images/imguidatechooser-nq8.png]]
[[https://github.com/Flix01/imgui/wiki/addons_branch_images/imguitoolbar_in_window_usage-nq8.png]]
[[https://github.com/Flix01/imgui/wiki/addons_branch_images/imguitoolbar-nq8.png]]
[[https://github.com/Flix01/imgui/wiki/addons_branch_images/imguilistview-nq8.png]]
[[https://github.com/Flix01/imgui/wiki/addons_branch_images/imguivariouscontrols_colorchooser.png]]
[[https://github.com/Flix01/imgui/wiki/addons_branch_images/imguivariouscontrols_popupmenu-nq8.png]]
[[https://github.com/Flix01/imgui/wiki/addons_branch_images/imguivariouscontrols_simplepopupmenu-nq8.png]]
[[https://github.com/Flix01/imgui/wiki/addons_branch_images/imguivariouscontrols_colorcombo.png]]
[[https://github.com/Flix01/imgui/wiki/addons_branch_images/imguivariouscontrols_progressbar-nq8.png]]
[[https://github.com/Flix01/imgui/wiki/addons_branch_images/imguipanelmanager-nq8.png]]

[[https://github.com/Flix01/imgui/wiki/addons_branch_images/imguitreeview.png]]
[[https://github.com/Flix01/imgui/wiki/addons_branch_images/imguiimagebutton.gif]]

[[https://cloud.githubusercontent.com/assets/9608982/17659257/abd31a04-62d1-11e6-9d1b-e6b344253418.gif]]
[[https://cloud.githubusercontent.com/assets/9608982/12275551/d531cb3a-b970-11e5-8162-293bad3e4560.gif]]

[[https://cloud.githubusercontent.com/assets/9608982/20539504/8810c7c0-b0f5-11e6-8048-e3d77c617846.png]]
[[https://cloud.githubusercontent.com/assets/9608982/19840157/a3d0aa96-9ef0-11e6-94f1-e6f26a162cdb.gif]]

[[https://github.com/Flix01/imgui/wiki/addons_branch_images/imguinodegrapheditor-nq8.png]]

[[https://cloud.githubusercontent.com/assets/9608982/17248681/4eb9b900-559c-11e6-85ae-4998ed56cd94.png]]
[[https://cloud.githubusercontent.com/assets/9608982/17868946/50223cb8-68b1-11e6-905f-d6c893767d14.png]]

![imguiimageeditor](https://cloud.githubusercontent.com/assets/9608982/23823420/7354bf54-0662-11e7-9294-af21baed9e3a.gif)
[[https://github.com/Flix01/imgui/wiki/addons_branch_images/main2.png]]

[[https://cloud.githubusercontent.com/assets/9608982/20314669/3fd1c274-ab5b-11e6-9156-a519fbf4714f.png]]
[[https://github.com/Flix01/imgui/wiki/addons_branch_images/imguicodeeditor-nq8.png]]
