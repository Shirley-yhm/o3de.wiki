## Switch Language
As what we have discussed in [Proposed RFC Feature: Internationalization Support
](https://github.com/o3de/sig-content/issues/114), language setting can be selected in Windows Installer and Project Manager. 

However, there are two issues unsolved:
1. In Windows Installer package, a combobox is needed for users to select preferred language.
    - Issue: It seems that Thmutil Combobox in WiX Toolset v3 doesn't support ListItem as child element for populating the list, while WiX Toolset v4 hasn't been officially released. In which case, we might have to find a new way to build Windows Installer package.
    - Possible solutions: 
        1. Wait for WiX Toolset v4 to fix this issue about Thmutil Combobox.
        2. Use Wix Schema instead Thmutil Schema to for UI to build Windows Installer package.
        3. Use C# to implement language setting for Windows Installer package.
2. In Project Manager, there is no suitable place to add language setting. Maybe we should add a tab like `Projects`, `Gems`, `Engine` for general settings including language setting.

In addition, since the internationalization feature is not yet finished, we should keep the entry hidden until everything is complete.

**Developers can modify the `SOFTWARE/O3DE/O3DE Editor/Settings/Language` value manually in the registry to make this work.** 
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



## Add Translations for New Strings
This part introduces how to add translation for new strings. 

- Strings that need to be translated on UI only need to be tagged once, so developers only need to tag the newly added strings.

**TODO**



## Add Another Language for Localization
This part introduces how to add another language for localization. Take Italian for example(assume that all strings have been tagged before).

1. Generate TS files of Italian using lupdate.

    - Add Italian into **LANGUAGES**
        ``` cmake
        # Code/Editor/Translations/CMakeLists.txt

        set(LANGUAGES zh_CN it_IT)
        ```

    - Folder *"Code/Editor/Translations/it_IT/"* will be created automatically after built.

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

3. Add translations for every module in corresponding TS files under *"Code/Editor/Translations/it_IT/"*.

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

    - Add Italian into **LANGUAGES**
        ``` cmake
        # Code/Editor/Translations/CMakeLists.txt

        set(LANGUAGES zh_CN it_IT)
        ```

    - Folder *"Assets/Editor/Translations/it_IT/"* will be created automatically after built.

