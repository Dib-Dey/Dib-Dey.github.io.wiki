Welcome to the Dib-Dey.github.io wiki!

# PyInstaller:

1.pip install pyinstaller

2.Go to your program’s directory and run:
`pyinstaller yourprogram.py`

3.More Info: https://realpython.com/pyinstaller-python/

-------------------------------------------------------------------------------------------------------------------
`Error loading Python DLL 'C:\ddey_documents\GitHub_projects\wx_calculator\CalC\build\Wx_CalC\python36.dll'.`
`LoadLibrary: The specified module could not be found.`

Had the same issue but then realized that I was inadvertently trying to execute the file in the build folder instead of the dist folder.