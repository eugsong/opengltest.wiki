Setting up OpenGL in Windows for Visual Studio 2013

Download compiled Windows binaries for freeglut and GLEW:
http://www.transmissionzero.co.uk/software/freeglut-devel/
http://sourceforge.net/projects/glew/files/glew/1.12.0/glew-1.12.0-win32.zip/download

Add Windows system variables (the directories depend on where you end up putting them):
    FREEGLUT_DIR = C:\lib\freeglut\
    GLEW_DIR = C:\lib\glew\

To Windows system Path variable, add these values (semi-colon separated):
    "C:\lib\freeglut\bin\x64"
    "C:\lib\glew\bin\Release\x64"
    

In VS2013...

Go to: "Project->Properties->Linker->Input"
Under "Additional Dependencies" click the dropdown, pick "<Edit...>", and enter the following:
freeglut.lib
glew32.lib