Create your own project templates easily with project template editor windows. See [Unity forum post](https://forum.unity.com/threads/will-we-be-able-to-define-our-own-templates.514093/#post-5560912) regarding project template structure.

### `UnityEditor.ProjectTemplateWindow`
Built-in internal window which allows to save project as template. Note that it's accessed via reflection hence compatibility with future Unity versions can get broken. Open window via **Window -> Pump Editor -> Project Templates -> Unity Project Template Window**.

### `PumpEditor.SaveProjectAsTemplateEditorWindow`
Pump Editor variation of save project as template editor window.

![save-project-as-template-editor-window](https://user-images.githubusercontent.com/5451929/76699724-39b91500-66eb-11ea-81a5-7ae69872f814.jpg)

Main differences vs `UnityEditor.ProjectTemplateWindow`:
* By default opens save template folder panel in **ProjectTemplates** in Unity installation folder (for Unity version you use to open editor window).
* Removes `ProjectSettings/ProjectVersion.txt` file on template creation.
* Allows to select default scene via object field so no need to type in scene path.
* Allows to replace template when saving. By default `EditorUtility.SaveProjectAsTemplate` does not remove any files in target folder which can be undesired if some of the files were removed from the project template is created from (when iterating on template creation).

Open window via **Window -> Pump Editor -> Project Templates -> Save Project As Template**.
