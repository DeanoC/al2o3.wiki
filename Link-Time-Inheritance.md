al2o3 trys to do major system inheritance at link time, where the implementation of a particular system interface is bound at link time rather than runtime.

This is done by having an interface library which has no implementation and multiple implementation libraries which you select when creating an app.

The advantage of this, is choice of implementation based on a variety of factors including but not limited to, platform, hardware, etc. with no major cost at run-time. It also allows tidy implementation for different OS and hardware.

The biggest disadvantage is that you can only have one implementation per app, this isn't usually an issue however in some case it is and will need another system (TODO).

Interface have a suffixed _interface to there library name, implementations have suffix _impl_XXX where XXX describes it in some way. The include file for the library would be the same as the library name.
eg
A link time library called gfx_image would have a interface library called gfx_image_interface and maybe an implementation called gfx_image_impl_base. To include a file from it would be #include "gfx_image/image.h"

