# Parameters #

## For both the Sort and Verify goal ##

| **Parameter** | **Default value** | **Description** | **Example**
|:------------------------|:-----------------------------|:------------------|:----------------|
|`<pomFile>?</pomFile>`| `pom.xml` | Location of the pomfile |`-Dsort.pomFile="myPom.xml"` <br><br> `<pomFile>myPom.xml</pomFile>` |
|`<encoding>?</encoding>`| `UTF-8` | Encoding for the files |`-Dsort.encoding="ASCII"` <br><br> `<encoding>ASCII</encoding>` |
|`<predefinedSortOrder>?</predefinedSortOrder>`|  [default\_1\_0\_0](http://code.google.com/p/sortpom/source/browse/sorter/src/main/resources/default_1_0_0.xml) | Select from [a number of predefined sort profiles](PredefinedSortOrderProfiles.md) if you cannot be bothered to use a sortOrderFile and the default sort order does not match. |`-Dsort.predefinedSortOrder="custom_1"` <br><br> `<predefinedSortOrder>custom_1</predefinedSortOrder>` |
|`<sortOrderFile>?</sortOrderFile>`| none | Custom sort order file read from either executing path, classpath or as URL. [File example](http://code.google.com/p/sortpom/source/browse/src/main/resources/default_1_0_0.xml) |`-Dsort.sortOrderFile=<br>"src/main/resources/customSortOrder.xml"` <br><br> `<sortOrderFile>src/main/resources/customSortOrder.xml<br></sortOrderFile> or <sortOrderFile>https://sortpom.googlecode.com/git/custom_1.xml<br></sortOrderFile>` |
|`<sortDependencies>?</sortDependencies>`| `none` | Comma-separated ordered list how dependencies should be sorted. [Sort mechanism](SortDependencies.md) [Warning](SortDependenciesWarning.md) |`-Dsort.sortDependencies=scope,artifactId` <br><br> `<sortDependencies>scope,artifactId</sortDependencies>` |
|`<sortPlugins>?</sortPlugins>`| `none` | Comma-separated ordered list how plugins should be sorted. [Sort mechanism](SortPlugins.md) [Warning](SortPluginsWarning.md) |`-Dsort.sortPlugins=groupId,artifactId` <br><br> `<sortPlugins>groupId,artifactId</sortPlugins>` |
|`<sortProperties>?</sortProperties>`| `false` | Should the Maven pom properties be sorted alphabetically. Affects both project/properties and project/profiles/profile/properties |`-Dsort.sortProperties=true` <br><br> `<sortProperties>true</sortProperties>` |
|`<createBackupFile>?</createBackupFile>`| `true` | Should a backup copy be created before sorting the pom |`-Dsort.createBackupFile=false` <br><br> `<createBackupFile>false</createBackupFile>` |
|`<backupFileExtension>?</backupFileExtension>`| `.bak` | Name of the file extension for the backup file |`-Dsort.backupFileExtension=".old"` <br><br> `<backupFileExtension>.old</backupFileExtension>` |
|`<lineSeparator>?</lineSeparator>`| [line.separator ](http://java.sun.com/j2se/1.5.0/docs/api/java/lang/System.html#getProperties%28%29) | Line separator for sorted pom. Can be either \n, \r or \r\n |`-Dsort.lineSeparator="\n"` <br><br> `<lineSeparator>\n</lineSeparator>` |
|`<expandEmptyElements>?</expandEmptyElements>`| `true` | Should empty xml elements be expanded.`<configuration></configuration>`or`<configuration/>` |`-Dsort.expandEmptyElements=false` <br><br> `<expandEmptyElements>false</expandEmptyElements>` |
|`<keepBlankLines>?</keepBlankLines>`| `false` | Should blank lines in the pom-file be perserved. A maximum of one line is preserved between each tag. |`-Dsort.keepBlankLines=true` <br><br> `<keepBlankLines>true</keepBlankLines>` |
|`<nrOfIndentSpace>?</nrOfIndentSpace>`| `2` | Number of space characters to use as indentation. A value of -1 indicates that a tab character should be used instead |`-Dsort.nrOfIndentSpace=4` <br><br> `<nrOfIndentSpace>4</nrOfIndentSpace>` |
|`<indentBlankLines>?</indentBlankLines>`| `false` | Should blank lines (if preserved) have indentation. |`-Dsort.indentBlankLines=true` <br><br> `<indentBlankLines>true</indentBlankLines>` |
|`<skip>?</skip>`| `false` | Set this to 'true' to bypass sorting of the pom.xml completely. |`-Dsort.skip=true` <br><br> `<skip>true</skip>` |

### For the Verify goal ###

| **Parameter**  | **Default value** | **Description** | **Example**
|:------------------------|:-----------------------------|:------------------|:----------------|
|`<verifyFail>?</verifyFail>`| `Sort` | Can be either [Sort, Stop or Warn](verifyFail.md) |`-Dsort.verifyFail="Stop"` <br><br> `<verifyFail>Stop</verifyFail>` |
