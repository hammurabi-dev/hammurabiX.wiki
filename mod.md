# A Brief Instruction for Adding Field Models

(feel free to contact the maintainer: jiaxin.wang@sjtu.edu.cn)

### step 0. the big picture

Before doing anything, user needs to know at least the most basic design of hammurabi X.
First of all, hammurabi is written in C++ (so users are assumed to be familar with the concept of "inheritance") with
- model class, (or "field" class in version earlier than 2.5), which take care all field models
- LoS integrator class, in charge of carrying out spectral and spatial integration
- and other auxiliray classes, e.g., grid class, which hosts numerical descriptions of physical fields.

In terms of physical field models, e.g., magnetic field, there exists a magnetic field base class.
In this base class, we define functions related to operations like assembling a magnetic field vector at given spatial position (in galactic centric frame).
We have already implemented some analytic field models (including the stochastic ones which are tightly binded to field grid and thus making modification/customization more complicated) as kind of examples to follow.

When a hammurabi X routine is executed, it first reads a given parameter file prepared in XML format.
A template is waiting for users to read in the "templates" directory.
Although it is recommended to keep all parameters recorded in the parameter file, we are indeed allowed to omit some entries which are not used for a practical case.
We recommend curious users to read the "param.cc" file and explore which entries are under conditional parsing algorithm.

The XML parameter file will tell the routine to call or not to call which modules/methods/functions.
We usually use the words "key", "entry", "element" or even "block" for mentioning a "< />" structure in the XML file, depends on the context.
We design the workflow in the "Pipeline" class, to make it available for users to customize.
The key for turning "something" on/off is either the existance of an entry in the XML file, e.g., elements in the "observable" block; or the "cue" attribute of an entry (or element in the view of ElementTree), e.g., in the field model blocks.
There is an exception, or outlier, in the numerical field I/O block, where we use "read" and "write" attributes, whcih takes either "1" or "0" for whether to read or/and write the field from/to the file system.

### step 1. which files to change

To practically make changes in field models, or to add new field models, we suggest users to start with the XML parameter file, because this is the clearest place to figure what we want, and the safehouse for us to restart when getting lost in the maze of source files.
Here we list the files in our path to the final accomplishment

- XML parameter file (better to be the template, since later we can debug our modification by simply "make test")
- param.h & param.cc

up to now, users can try the sanity test (in version 2.5+) or just run any routine to see if the parameters can be safely parsed.

- xxxfield.h (the xxx can be "b", "te" and "cre", etc.)
- xxxmodel.cc (or xxxfield.cc in version < 2.5)

In version earlier than 2.5, users also have to make changes in the "pipeline" class, to make sure the base class pointer can be linked to the new derived class instance.
In version 2.5+, all we need to modify is the constructor of the field base class, where decisions are made to whether "add" one field implementation or not.

### step 2. tips and hints

First of all, find which field we want to add/modify, and also the corresponding XML block.
Add/modify parameters there, in the similar way as examples are written.
Once get confused with either the parameter name or attribute value, turn to the "param.h" and "param.cc" files and see how the examples are used.
We believe the simplest example would be the "unif" field models.

The field parameters are collected as C++ structure, make sure the structure names are unique.

We believe most of the errors will appear in the parameter parsing phase, don't panic when seeing a segmentation fault, this means you're just a few typos from the success.

It's always a good practice to dump the newly implemented field model to "grid" and then to the file system, this will help you visualize the field vectors. Note that upon writing field out, we use the "double" data type and binary file format. The vector order is "x->y->z" and so is the indecing order, if you feel confused, please read the "export_grid" functions.


### step 3. to skip all above

If you feel unhappy about the complicated code-editing work, there indeed a way to avoid all those steps. Yes, that's by using numerical field description. The cost is not able to have an exact field value at any position, but via linear interpolation from the field mesh/grid. Don't be sad about the resolution lost here, we gain around 4x speed up in computing field values. All we need to be careful with is the format, data type and the ordering of the numerical field input file, and the parameter file needs to know the mesh/grid shape.



