There are two versions of cmft tools : [CommandLine](https://github.com/dariomanesku/cmft), [GUI](https://github.com/dariomanesku/cmftStudio).

To build these tools, you need to make sure that Linux make command already installed. `make --v` can help to check.

If you don't have make command, you have multiple options to install it:
* wsl
* mingw
* chocolate
* ...

After make, it generated multiple project files but vs2013 is too old. You need to copy ..\CatDogEngine\Engine\Source\ThirdParty\bx\tools\bin\<YOUR_PLATFORM>\genie file to cmft repo : ..\cmftStudio\dependency\cmft\dependency\bx\tools\bin\<YOUR_PLATFORM>\genie.exe.

Then you need to modify makefile, search "$(GENIE) --file=scripts/main.lua vs2013". Delete all platforms you don't need to add "$(GENIE) --file=scripts/main.lua vs2022" instead.

![image](https://github.com/CatDogEngine/CatDogEngine/assets/75730859/cef9b47c-9b9c-4b8b-b9c7-a8c738567aa7)


Generate vs2022 project file and open it to compile:
`4>example-commonDebug.lib(nanovg.obj) : error LNK2005: stbi_convert_iphone_png_to_rgb already defined in cmftDebug.lib(stb_image.obj)`

Symbol redefined link errors are from stb image lib. To skip it, you can add `/FORCE:MULTIPLE` in the link option.

![image](https://github.com/CatDogEngine/CatDogEngine/assets/75730859/bb5d3a87-4adc-4638-976c-f1b9be788752)

Then, it should be OK to compile without errors:

![image](https://github.com/CatDogEngine/CatDogEngine/assets/75730859/67ea8b77-b7f7-4861-a5ee-c7e9ef0853a6)

