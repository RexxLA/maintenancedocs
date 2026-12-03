# Building ooRexx on Windows: a guide for first-time builders

This guide is for someone who knows ooRexx but has never built it: you want
to change something (a class in `CoreClasses.orx`, say), build an interpreter
with your change, and run the test suite against it. It goes from installing
the tools to running the tests. It does not cover building the installer.

## 1. The ideas you need

- **CMake** does not build anything itself. It reads `CMakeLists.txt` at the
  root of `main/trunk` and writes the build files for a tool that does the
  actual compiling. That step is called *configuring*, and you do it once per
  build folder.
- **Ninja** and **NMake** are two such tools. Both work. NMake is the one
  `CMake-build-readme.txt` uses, but it compiles one file at a time. Ninja
  uses all your cores, so a full build is several times faster. Both come
  with Visual Studio. This guide uses Ninja; section 7 has the NMake
  equivalents.
- **The build folder** is where everything CMake and Ninja produce goes. It
  must be outside the source tree. You can delete it at any time and start
  again: nothing in it is yours.
- **`rexx.img`** is the saved image of the interpreter's built-in classes. It
  is made during the build by a program called `rexximage`, which loads
  `CoreClasses.orx`, `StreamClasses.orx` and the other `.orx` files. If you
  change one of them, `rexx.img` has to be rebuilt; Ninja does that for you
  (section 5).

## 2. Install the tools

**Visual Studio.** Visual Studio 2022 and 2026 both work. Install Visual
Studio Community (free) or, if you don't want the IDE, the Build Tools for
Visual Studio. In the installer:

1. Select the **"Desktop development with C++"** workload.
2. In the installation details on the right, check that **"C++ CMake tools
   for Windows"** is selected (it is by default). It installs CMake and Ninja
   together with the compiler, so you don't need to install CMake separately.

**SVN.** Install TortoiseSVN with the command-line client, as described in
section 4 of the [Committing guide](Committing%20guide.md). You only need the
SSH setup in that guide if you are going to commit.

## 3. Check out the sources

You need two trunks: `main` (the interpreter) and `test` (the test suite).
Don't check out the whole of `code-0`: it is very large, and you don't need
it. Choose a folder, for example `C:\oorexx`, and from it:

```
svn checkout https://svn.code.sf.net/p/oorexx/code-0/main/trunk main\trunk
svn checkout https://svn.code.sf.net/p/oorexx/code-0/test/trunk test\trunk
```

This is a read-only checkout. If you are a committer, use the `svn+ssh://`
URLs from the Committing guide instead (or `svn relocate` later, as it
explains).

Use a **checkout**, not `svn export` or a source zip. The build takes its
revision number from the `.svn` folder of the working copy; without it the
interpreter says it is r0, and some things refuse to work with an r0
interpreter (section 8).

## 4. Configure and build

Open **"x64 Native Tools Command Prompt for VS 2026"** (or "for VS 2022")
from the Start menu. A plain `cmd` or PowerShell window will not do: it does
not have the compiler in its environment.

Create the build folder and configure it:

```
mkdir C:\oorexx\build
cd C:\oorexx\build
cmake -G Ninja -DCMAKE_BUILD_TYPE=Release C:\oorexx\main\trunk
```

Near the end of its output, CMake shows the revision it found
(`Revision Number`); it should be the one you checked out. Then build:

```
ninja
```

The first build compiles everything and takes a few minutes. When it ends,
the interpreter, its DLLs and `rexx.img` are in `C:\oorexx\build\bin`.

You only configure once. From then on, `ninja` from `C:\oorexx\build` is all
you need, also after `svn update`: it rebuilds only what changed, and runs
CMake again by itself if a `CMakeLists.txt` changed.

For debugging the C++ code, configure a second build folder with
`-DCMAKE_BUILD_TYPE=Debug`.

## 5. Make your change and rebuild

Edit the files in the **source tree**. The built-in classes are in
`C:\oorexx\main\trunk\interpreter\RexxClasses\` (`CoreClasses.orx`,
`StreamClasses.orx`, `CommandClasses.orx`).

The build folder has copies of these files: don't edit them. The build
copies a source file over its copy when the source changes, so an edit made
in the build folder is lost, or, worse, used once and then silently
replaced.

Then run `ninja` again from `C:\oorexx\build`. After a change to a `.orx`
file it only copies the file and rebuilds `rexx.img`, which takes a few
seconds.

## 6. Run your interpreter and the test suite

If you also have an installed ooRexx, its `bin` folder is in your `PATH`.
Put your build first, in the prompt you are going to use, so that `rexx`
means your build and nothing else:

```
set PATH=C:\oorexx\build\bin;%PATH%
rexx -v
```

`rexx -v` should show the version (5.3.0 at the time of writing) and the
revision you checked out. Check it every time you open a new prompt: if it
shows a different revision, you are running the installed ooRexx.

To run a program: `rexx C:\path\to\your_test.rex`.

The test suite is run from the root of `test\trunk`. One test group:

```
cd C:\oorexx\test\trunk
rexx testOORexx.rex -f ooRexx\base\class\DateTime.testGroup
```

The whole suite (it takes several minutes):

```
rexx testOORexx.rex
```

The summary at the end gives the number of tests, failures and errors. A few
tests may fail on your machine for reasons that have nothing to do with your
change (network, locale, permissions). So run the suite once **before** your
change and once **after**, and compare the two: what matters is what your
change makes fail, not the total.

## 7. With NMake instead of Ninja

Use a new, empty build folder: a folder configured for one tool cannot be
reused for the other. Then:

```
cmake -G "NMake Makefiles" -DCMAKE_BUILD_TYPE=Release C:\oorexx\main\trunk
nmake
```

and `nmake` instead of `ninja` everywhere above.

## 8. When things go wrong

| What you see | Why, and what to do |
|---|---|
| CMake: `No CMAKE_CXX_COMPILER could be found`, or `'cl' is not recognized` | The prompt is not a Native Tools Command Prompt (section 4). Open the right one, delete the build folder and configure again. |
| CMake: `unable to find a build program corresponding to "Ninja"` | "C++ CMake tools for Windows" is not installed. Add it with the Visual Studio Installer (Modify). |
| CMake: `Does not match the generator used previously` | The build folder was configured with another generator (NMake/Ninja) or another Visual Studio. Use a new, empty build folder. |
| `rexx -v` shows r0 | The sources come from an export or a zip, not from a checkout. Check out (section 3) and build again in a new build folder. |
| `rexx -v` shows another revision, or your change has no effect | You are running an installed ooRexx: set the `PATH` (section 6). Or you edited the copy in the build folder (section 5). |
| The build stops with an error | Run `ninja` again so that the error is the last thing on the screen, and copy the last lines when you ask for help on the ooRexx developers' list. |

## References

- `CMake-build-readme.txt`, in the root of `main/trunk`: the official build
  notes for all platforms, including the Windows installer.
- [Committing guide](Committing%20guide.md): SVN, working copies, and how to
  commit what you build.
- Visual Studio downloads: <https://visualstudio.microsoft.com/downloads/>
- CMake documentation: <https://cmake.org/documentation/>
