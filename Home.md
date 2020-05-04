# hammurabi X online documentation

- [installation instruction](https://github.com/hammurabi-dev/hammurabiX/wiki/install)

- [version record](https://github.com/hammurabi-dev/hammurabiX/wiki/version)

- [structure design](https://github.com/hammurabi-dev/hammurabiX/wiki/design)

- [performance & precision](https://github.com/hammurabi-dev/hammurabiX/wiki/perf)

- [author list](https://github.com/hammurabi-dev/hammurabiX/wiki/author)

### to customization:

- [modification isntructions](https://github.com/hammurabi-dev/hammurabiX/wiki/mod)

### about contribution:

We welcome contributions to the source code and documentation from all, with simple rules:

- Please **fork** from the **fix** branch first and create you **pull request** to the **fix** branch, except for some simple modifications.

- Notice that the C++ source code follows certain **indentation** style, and there exist a simple script for auto-correct that, for example, after adding your modifications to your local git, try
```
$ ./contrib/utilities/indent-all
```
this script will try to download some extra files (which is excluded from the git by .gitignore) and apply the indentation automatically, what you need to do is to double-check the modifications by
```
$ git status
```
(We acknowledge indentation scripts copied from the [deal.II](https://www.dealii.org/) library.)

- Please let us know if you would like to join us as a contributor or co-author in the [author list].

- In terms of scientific suggestions or if you want to enrich the physical models or numerical algorithms, you are very welcomed to contact the [authors](https://github.com/hammurabi-dev/hammurabiX/wiki/author) who are currently taking care of the development.

