# The two parameters that can affect your build #

The parameters are turned off by default. So only turn them on if you know what you are doing.

## The parameter **sortDependencies** can affect compilation ##

Maven reads dependencies according to the order in the pom-file when compiling. Rearranging the order may affect the compilation output.

## The parameter **sortPlugins** can affect compilation ##

If two plugins executes in the same phase, the order in pom-file will determine which plugin to execute first. Sorting the plugins may cause the compilation to fail if the result of one plugin is dependent on another.

If you have replaced an ant-script with the antrun plugin tasks, you know what I mean.