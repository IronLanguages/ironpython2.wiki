# Google Summer of Code 2012 Ideas
[Google Summer of Code](http://www.google-melange.com/gsoc/homepage/google/gsoc2012) is a program that pays students to write open source code. IronPython is participating under the umbrella of the [Python Software Foundation](http://python.org/psf/), which is the nonprofit organization that manages the development of Python.

Feel free to add ideas to this page.

**Students**: [The PSF has guidelines](http://wiki.python.org/moin/SummerOfCode/Expectations) for participating in GSoC; so does [the Mono project](http://www.mono-project.com/GSoC_Rules). You will have to apply directly to those organizations us.

***
## IronPython 3 Support
The nature of Python 3 means that it will be easier for IronPython to be compatible with it than Python 2. Almost all of the changes from Python 2 to 3 are codified in the 3xxx series PEPs; these will need to be sifted through and implemented.

Components: parser, modules, library, tests
Deliverables: A list of PEPs that need to be implemented, and implementations of as many as possible.
Mentor: Jeff Hardy (jdhardy)

## Improve IronPython Compatibility
IronPython's compatibility with CPython is lacking in some areas. Large portions of the Python standard test suite do not pass; making these tests pass would greatly improve IronPython's compatibility. Having a major application or framework (i.e. Django) running would also further this goal.

Components: library, modules, tests
Deliverables: The standard CPython test suite should completely pass (with tests skipped if necessary), as well as the test suite for a major application/framework of the student's choosing.
Mentor: Jeff Hardy (jdhardy)

## IronPython Mobile Support
This project is all about improving support for IronPython on mobile devices, specifically Android (through MonoDroid) and iOS (through MonoTouch). iOS in particular is tricky because no dynamic code gen is allowed, and IronPython depends on it in a few places. Improved Windows Phone support would be an added bonus.

This project may fit better under the Mono project instead of the PSF.

Components: Code generation, modules, compiler, tests
Deliverables: Pass as much of the IronPython test suite as possible and demonstrate a moderately complex app running on a mobile device. This includes figuring out a packaging and deployment strategy for each platform.
Mentor: Jeff Hardy (jdhardy)