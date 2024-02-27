## Parameters ##

### For both the Sort and Verify goal ###

(These wiki pages are narrow, so scroll to the right for an example)

| **Parameter** | **Default value** | **Description** | **Example**
|:------------------------|:-----------------------------|:------------------|:----------------|
|`<pomFile>`| `pom.xml` | Location of the pomfile. Sidenote: [Sorting other XML](SortingOtherXml) |`-Dsort.pomFile="myPom.xml"` <br><br> `<pomFile>myPom.xml</pomFile>` |
|`<encoding>`| `UTF-8` | Encoding for the files |`-Dsort.encoding="ASCII"` <br><br> `<encoding>ASCII</encoding>` |
|`<predefinedSortOrder>`|  [recommended\_2008\_06](https://raw.githubusercontent.com/Ekryd/sortpom/master/sorter/src/main/resources/recommended_2008_06.xml) | Select from [a number of predefined sort profiles](PredefinedSortOrderProfiles) if the default sort order does not match. The default value was changed from default_1_0_0 to recommended_2008_06 in SortPom version 3.0.0 |`-Dsort.predefinedSortOrder="custom_1"` <br><br> `<predefinedSortOrder>custom_1</predefinedSortOrder>` |
|`<sortOrderFile>`| `none` | Custom sort order file read from either executing path, classpath or as URL. [File example](https://raw.githubusercontent.com/Ekryd/sortpom/master/sorter/src/main/resources/custom_1.xml) |`-Dsort.sortOrderFile=<br>"src/main/resources/customSortOrder.xml"` <br><br> `<sortOrderFile>src/main/resources/customSortOrder.xml<br></sortOrderFile> or <sortOrderFile>https://raw.githubusercontent.com/Ekryd/sortpom/master/sorter/src/main/resources/custom_1.xml<br></sortOrderFile>` |
|`<sortDependencies>`| `none` | Comma-separated ordered list how dependencies should be sorted. [Sort mechanism](SortDependencies). [Warning!](Parameters-that-can-affect-your-build) |`-Dsort.sortDependencies=scope,artifactId` <br><br> `<sortDependencies>scope,artifactId</sortDependencies>` |
|`<sortPlugins>`| `none` | Comma-separated ordered list how plugins should be sorted. [Sort mechanism](SortPlugins). [Warning!](Parameters-that-can-affect-your-build) |`-Dsort.sortPlugins=groupId,artifactId` <br><br> `<sortPlugins>groupId,artifactId</sortPlugins>` |
|`<sortProperties>`| `false` | Should the Maven pom properties be sorted alphabetically. Affects both project/properties and project/profiles/profile/properties |`-Dsort.sortProperties=true` <br><br> `<sortProperties>true</sortProperties>` |
|`<sortModules>`| `false` | Should the Maven pom sub modules be sorted alphabetically. [Warning!](Parameters-that-can-affect-your-build) |`-Dsort.sortModules=true` <br><br> `<sortModules>true</sortModules>` |
|`<sortExecutions>`| `false` | Should the Maven pom execution sections be sorted by phase and then alphabetically. [Warning!](Parameters-that-can-affect-your-build) |`-Dsort.sortExecutions=true` <br><br> `<sortExecutions>true</sortExecutions>` |
|`<sortDependencyManagement>`| `<fallback>` | Comma-separated ordered list how dependencies in dependency management should be sorted. [Sort mechanism](SortDependencies). If not set, then fallback value is taken from sortDependencies |`-Dsort.sortDependencyManagement=groupId,artifactId` <br><br> `<sortDependencyManagement>groupId,artifactId</sortDependencyManagement>` |
|`<sortDependencyExclusions>`| `none` | Comma-separated ordered list how exclusions, for dependencies, should be sorted. [Sort mechanism](SortDependencies). |`-Dsort.sortDependencyExclusions=groupId,artifactId` <br><br> `<sortDependencyExclusions>groupId,artifactId</sortDependencyExclusions>` |
|`<createBackupFile>`| `true` | Should a backup copy be created before sorting the pom |`-Dsort.createBackupFile=false` <br><br> `<createBackupFile>false</createBackupFile>` |
|`<backupFileExtension>`| `.bak` | Name of the file extension for the backup file |`-Dsort.backupFileExtension=".old"` <br><br> `<backupFileExtension>.old</backupFileExtension>` |
|`<lineSeparator>`| [line.separator](http://java.sun.com/j2se/1.5.0/docs/api/java/lang/System.html#getProperties%28%29) | Line separator for sorted pom. Can be either \n, \r or \r\n |`-Dsort.lineSeparator="\n"` <br><br> `<lineSeparator>\n</lineSeparator>` |
|`<ignoreLineSeparators>`| `true` | Ignore line separators when comparing current POM with sorted one. If parameter is `false` then comparison will take the line separators into consideration. |`-Dsort.ignoreLineSeparators="false"` <br><br> `<ignoreLineSeparators>false</ignoreLineSeparators>` |
|`<expandEmptyElements>`| `true` | Should empty xml elements be expanded.`<configuration></configuration>` or `<configuration />` |`-Dsort.expandEmptyElements=false` <br><br> `<expandEmptyElements>false</expandEmptyElements>` |
|`<spaceBeforeCloseEmptyElement>`| `false` | Should non-expanded empty xml elements contain space or not.<br>`<configuration />` or `<configuration/>`. The default value was changed from true to false in SortPom version 3.0.0 |`-Dsort.spaceBeforeCloseEmptyElement=true` <br><br> `<spaceBeforeCloseEmptyElement>true</spaceBeforeCloseEmptyElement>` |
|`<keepBlankLines>`| `true` | Should blank lines in the pom-file be perserved. A maximum of one line is preserved between each tag. The default value was changed from false to true in SortPom version 3.0.0 |`-Dsort.keepBlankLines=false` <br><br> `<keepBlankLines>false</keepBlankLines>` |
|`<endWithNewline>`| `true` | Whether to ensure that sorted pom ends with a newline. |`-Dsort.endWithNewline=false` <br><br> `<endWithNewline>false</endWithNewline>` |
|`<keepTimestamp>`| `false` | Whether to keep the file timestamps of old POM file when creating new POM file. |`-Dsort.keepTimestamp=true` <br><br> `<keepTimestamp>true</keepTimestamp>` |
|`<nrOfIndentSpace>`| `2` | Number of space characters to use as indentation. A value of -1 indicates that a tab character should be used instead |`-Dsort.nrOfIndentSpace=4` <br><br> `<nrOfIndentSpace>4</nrOfIndentSpace>` |
|`<indentBlankLines>`| `false` | Should blank lines (if preserved) have indentation. |`-Dsort.indentBlankLines=true` <br><br> `<indentBlankLines>true</indentBlankLines>` |
|`<indentSchemaLocation>`| `false` | Places the xsi:schemaLocation attribute of the project xml tag on its own line. Reduces the problem where the project xml tag is over 200 characters. |`-Dsort.indentSchemaLocation=true` <br><br> `< indentSchemaLocation >true</indentSchemaLocation >` |
|`<quiet>`| `false` | Set this to 'true' to disable plugin info output. |`-Dsort.quiet=true` <br><br> `<quiet>true</quiet>` |
|`<skip>`| `false` | Set this to 'true' to bypass sorting of the pom.xml completely. |`-Dsort.skip=true` <br><br> `<skip>true</skip>` |

### For the Sort goal only ###

None special.

### For the Verify goal only ###

See [SortPom used on build server](SortPom-and-Build-Servers)

| **Parameter**  | **Default value** | **Description** | **Example**
|:------------------------|:-----------------------------|:------------------|:----------------|
|`<verifyFail>`| `Sort` | Can be either [Sort, Stop or Warn](VerifyFail) |`-Dsort.verifyFail="Stop"` <br><br> `<verifyFail>Stop</verifyFail>` |
|`<verifyFailOn>`| `XmlElements` | What kind of differences should trigger verify failure. Can be either [XmlElements or Strict](VerifyFailOn). Can be combined with ignoreLineSeparators |`-Dsort.verifyFailOn="Strict"` <br><br> `<verifyFailOn>Strict</verifyFailOn>` |
|`<violationFilename>`| `none` | Enter a [filename](ViolationFile), e.g. target/sortpom_reports/violation.xml to save a report if the verification failed. It is the responsibility of the build job to remove any previous violation file as the plugin will not clear it (just overwrite it if a new is generated). |`-Dsort.violationFilename="target/sortpom_reports/violation.xml"` <br><br> `<violationFilename>target/sortpom_reports/violation.xml</violationFilename>` |

## Ignoring Sections ##
The pom.xml can be enhanced so that sections of the pom can be excluded from the sorting process.
See [IgnoringSections](IgnoringSections)

## Comments ##
Comments in the pom.xml are also sorted. They are bound to follow the following xml element.
[Comments](Comments)