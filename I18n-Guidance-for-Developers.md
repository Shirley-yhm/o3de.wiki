Please read [Proposed RFC Feature: Internationalization Support](https://github.com/o3de/sig-content/issues/114) first.

## Switch Language
As what we have discussed in the RFC, language setting can be selected in Windows Installer and Project Manager. 

However, there are two issues unsolved and we are working on them.
1. In Windows Installer package, a combobox is needed for users to select preferred language.
    - Issue: It seems that Thmutil Combobox in WiX Toolset v3/v4 doesn't support ListItem as child element for populating the list. In which case, we might have to find a new way to build Windows Installer package.
    - Possible solutions: 
        1. Wait for WiX Toolset to fix this issue about Thmutil Combobox.
        2. Use Wix Schema instead Thmutil Schema for UI to build Windows Installer package.
        3. Use C# to implement language setting for Windows Installer package.
2. In Project Manager, there is no suitable place to add language setting. Maybe we should add a tab like `Projects`, `Gems`, `Engine` for general settings including language setting.

In addition, since the i18n feature is not yet finished, we should keep the entry hidden until everything is complete.

**You can modify `SOFTWARE/O3DE/O3DE Editor/Settings/Language` value manually in the registry to make it work.** 
- 0 means English, 1 means Chinese, 2 means Italian, and so on...
    ``` c++
    // Code/Framework/AzToolsFramework/AzToolsFramework/Translation/Translation.h
    namespace AzToolsFramework
    {
        enum class Language
        {
            English,
            Chinese,
            Italian
        };
    } // namespace AzToolsFramework
    ```

- `LY_I18N_BUILD`(ON/OFF) is used to set whether to generate translation files.

- `LY_I18N_LANGUAGE` is used to set languages set. For example, -DLY_I18N_LANGUAGE="zh_CN;it_IT" means Chinese and Italian tranlation files will be generated.



## Add Translations for New Module
This part introduces how to add translation for new module like every Gem. 
 - Please refer to `Technical design description` in [Proposed RFC Feature: Internationalization Support](https://github.com/o3de/sig-content/issues/114).



## Add Translations for New Strings
This part introduces how to add translation for new strings. 

- Strings that need to be translated on UI only need to be tagged once, so you only need to tag the newly added strings.

1. If the string is in a subclass of `QObject`, just wrap it with `tr()`.
2. If the string is in an environment of QT, it can be wrapped with `QObject::tr()` or `SubclassOfQObject::tr()`.
3. For other strings, tags should be added using `QT_TRANSLATE_NOOP` macro. Then `QCoreApplication::translate()` should be called to read the translation when the tagged string is used.
    ``` c++
    // Tag text and tooltip of the button.
    void CEditorPreferencesPage_ViewportCamera::CameraMovementSettings::Reflect(AZ::SerializeContext& serialize)
    {
        editContext->Class<CameraMovementSettings>("Camera Movement Settings", "")
        ->DataElement(AZ::Edit::UIHandlers::Button, &CameraMovementSettings::m_resetButton, "", QT_TRANSLATE_NOOP("Reflect", "Restore camera movement settings to defaults"))
        ->Attribute(AZ::Edit::Attributes::ButtonText, QT_TRANSLATE_NOOP("Reflect", "Restore defaults"))
    }

    // Read translation of buttons' text.
    void PropertyButtonCtrl::SetButtonText(const char* text)
    {
        m_button->setText(QCoreApplication::translate("Reflect", text));
    }

    // Read translation of buttons' tooltip.
    void PropertyButtonCtrl::SetButtonToolTip(const char* description)
    {
        m_button->setToolTip(QCoreApplication::translate("Reflect", description));
    }
    ```
- For the above three cases, strings will be added into the corresponding TS file automatically.

4. For strings not in source code, such as material asset, you need to add the corresponding TS file manually.
    
    Take `Gems/Atom/Feature/Common/Assets/Materials/Types/MaterialInputs/BaseColorPropertyGroup.json` for example.
    ``` json
    {
        "name": "baseColor",
        "displayName": "Base Color",
        "description": "Properties for configuring the surface reflected color for dielectrics or reflectance values for metals.",
        "properties": [
            {
                "name": "color",
                "displayName": "Color",
                "description": "Color is displayed as sRGB but the values are stored as linear color.",
                "type": "Color",
                "defaultValue": [ 1.0, 1.0, 1.0 ],
                "connection": {
                    "type": "ShaderInput",
                    "name": "m_baseColor"
                }
            }
        ]
    }
    ```
    1. Add TS files in `Code/Editor/Translations/[language]/` folder named `MaterialProperty_[language].ts` .
        ``` ts
        <?xml version="1.0" encoding="utf-8"?>
        <!DOCTYPE TS>
        <TS version="2.1" language="zh_CN">
        </TS>
        ```
    2. To translate properties in `BaseColorPropertyGroup.json`, you need to add `<message>` node in TS file.
        ``` ts
        <?xml version="1.0" encoding="utf-8"?>
        <!DOCTYPE TS>
        <TS version="2.1" language="zh_CN">
        <context>
            <name>PropertyInspector</name>
            <message>
                <source>Base Color</source>
                <translation>基础颜色</translation>
            </message>
            <message>
                <source>Properties for configuring the surface reflected color for dielectrics or reflectance values for metals.</source>
                <translation>配置金属表面反射值或者非金属表面反射颜色的属性</translation>
            </message>
            <message>
                <source>Color</source>
                <translation>颜色</translation>
            </message>
            <message>
                <source>Color is displayed as sRGB but the values are stored as linear color.</source>
                <translation>颜色显示为sRGB但是数值被存储为线性颜色空间</translation>
            </message>
        </context>
        </TS>
        ```
    3. Read translations in source code where they are set on UI. The first parameter in QCoreApplication::translate() should be correspond to `<name>` node in TS file.
        ``` c++
        // Before:
        groupHeader->setText(groupDisplayName.c_str());
        groupHeader->setToolTip(groupDescription.c_str());

        // After:
        groupHeader->setText(QCoreApplication::translate("PropertyInspector", groupDisplayName.c_str()));
        groupHeader->setToolTip(QCoreApplication::translate("PropertyInspector", groupDescription.c_str()));
        ```
    4. Load translator of `MaterialProperty` in `Gems/Atom/Tools/MaterialEditor/Code/Source/MaterialEditorApplication.cpp`.
        ``` c++
        void MaterialEditorApplication::InstallEditorTranslators()
        {
            QStringList translatorNames = {"Atom", "AzToolsFramework", "AzQtComponents", "qtbase", "MaterialProperty"};

            for (QString trans : translatorNames)
            {
                m_translators.append(AzToolsFramework::CreateAndLoadTranslator(trans));
            }
        }
        ```



## Add Another Language for Localization
This part introduces how to add another language for localization. Take Italian for example(assume that all strings have been tagged before).

1. Generate TS files of Italian using lupdate.

    - Add Italian into **LY_I18N_LANGUAGE**
        ``` cmake
        cmake -B ... -DLY_I18N_BUILD=ON -DLY_I18N_LANGUAGE="zh_CN;it_IT"
        ```

    - Folder `Code/Editor/Translations/it_IT/` will be created automatically after built.

2. Add Italian in language setting.

    ``` c++
    // Code/Framework/AzToolsFramework/AzToolsFramework/Translation/Translation.h

    namespace AzToolsFramework
    {
        enum class Language
        {
            English,
            Chinese,
            Italian
        };

        // ...

        inline QTranslator* CreateAndLoadTranslator(const QString& modulename)
        {
            QString filename;
            switch (AzToolsFramework::GetLanguage())
            {
            case AzToolsFramework::Language::Chinese:
                filename = "zh_CN/" + modulename + "_zh_CN.qm";
                break;
            case AzToolsFramework::Language::Italian:
                filename = "it_IT/" + modulename + "_it_IT.qm";
                break;
            default:
                break;
            }
 
            return LoadTranslator(filename);        
        }
    } // namespace AzToolsFramework
    ```

3. Add translations for every module in corresponding TS files in `Code/Editor/Translations/it_IT/` folder.

    - Strings have been tagged before, and they will be like:
        ``` ts
        // Code/Editor/Translations/it_IT/Example.ts

        <message>
            <location filename="../relative_path/Example.cpp" line="100"/>
            <source>Hello</source>
            <translation type="unfinished"></translation>
        </message>
        ```

    - TS files are in type of XML. Translations can be added manually into the corresponding file, or using Qt Linguist tool. Then they will be like:
        ``` ts
        // Code/Editor/Translations/it_IT/Example.ts

        <message>
            <location filename="../relative_path/Example.cpp" line="100"/>
            <source>Hello</source>
            <translation>你好</translation>
        </message>
        ```

    - Every time the source code is recompiled, line numbers in TS files will be updated automatically. In this case, there is no need to reupload TS files. There are three situations where the corresponding TS file needs to be uploaded into the repository.
        1. A new TS file is added.
        2. A new string is tagged and extracted into the TS file.
        3. A string in the TS file is retranslated.


4. Generate QM files from TS files of Italian using `lrelease`.

    - Folder `Assets/Editor/Translations/it_IT/` will be created automatically after built.

