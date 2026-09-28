### General information

Several plugins for the ontology editor [Protégé](https://protege.stanford.edu/) are part of Evee. These plugins are found in the sub-module `evee-protege` (see [Project structure and dependencies](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Project-structure-and-dependencies)).

Protégé uses the OSGI framework. This framework allows for easy adding of new functionalities via plugins, but in the beginning it can be cumbersome to set up the build process. The Protégé wiki contains an overview on [how to create plugins](https://protegewiki.stanford.edu/wiki/PluginAnatomy).

The OSGI framework works with `bundles`, which are jar files with additional information in the file `MANIFEST.MF`. The `MANIFEST.MF` can be found in the directory `META-INF` of the jar. To create these `bundles`, Evee uses the `maven-bundle-plugin`. Documentation on this maven plugin can be found [here](https://felix.apache.org/documentation/subprojects/apache-felix-maven-bundle-plugin-bnd.html). The `maven-bundle-plugin` is actually built with the `bnd tool`, documentation to which can be found [here](https://bnd.bndtools.org/) (this can be helpful to get further information on some tags that are not described in the documentation of the maven plugin). 

The most important parts of the `MANIFEST.MF` are `Bundle-Name`, `Export-Package` and `Import-Package`. In our case, this `MANIFEST.MF` is written automatically by maven as part of the build process. Therefore, this page explains these fields by describing the relevant information in the `pom.xml` of the sub-modules of `evee-protege`. Besides this information in the `pom.xml`, the second most important file is the `plugin.xml`, which needs to be added as a resource to the jar in order for Protégé to know how to access the Evee plugins.

### The pom.xml

To create a bundle, the `pom.xml` needs to specify `bundle` in the `packaging` tag. Furthermore, any jar that contains plugins for Protégé needs to include a file named `plugin.xml` as a resource.

To create the bundles via maven, Evee uses the `maven-bundle-plugin` with the goal `manifest`. The following tags are important when using this plugin:

- `Bundle-SymbolicName`: This does not define the name of the created jar file, but instead the name under which the bundle can be found by the OSGI framework. The name can be chosen arbitrarily. However, when creating a new extension point for other plugins to hook into, the bundle symbolic name needs to coincide with the `pluginID` that is used in the plugin loader (see the section "The plugin.xml" below for more information or TODO for an example).
- `Import-Package`: This tag specifies which dependencies should be imported at runtime from Protégé (or any plugin that exports them). These dependencies will not be added to the resulting jar file.
- `Export-Package`: This tag specifies which dependencies should be added to the resulting jar file and made available to other plugins.
- `Private-Package`: This tag specifies which dependencies should be added to the resulting jar file but not be made available to other plugins.

Each line in these `package` statements has the form `packageName.className;[options],`. Here, `packageName.className` refers to java package and class names. Alternatively, the file name can be exchanged for a `*` in order to include all files belonging to this package.

Writing these `package` statements sometimes involves a lot of trial and error by starting Protégé and seeing if any (transitive) dependencies are missing, adding these dependencies - ideally via the `Import-Package` statement, and, if that is not possible, then via the `Private-Package` statement - and repeating the process until all dependencies can be resolved. The following error message found in the Protégé log is an indicator of a missing dependency:

```
2024-07-24 17:57:17.847 [FelixStartLevel] ERROR FrameworkSlf4jLogger    Error starting file:/D:/Programs/Protege-5.5.0-win/Protege-5.5.0/plugins/evee-protege-abduction-capi-0.3.jar
org.osgi.framework.BundleException: Unable to resolve evee-protege-abduction-capi [22](R 22.0): missing requirement [evee-protege-abduction-capi [22](R 22.0)] osgi.wiring.package; (&(osgi.wiring.package=de.tu_dresden.inf.lat.evee.general.tools)(version>=0.3.0)(!(version>=1.0.0))) [caused by: Unable to resolve de.tu_dresden.inf.lat.evee [24](R 24.0): missing requirement [de.tu_dresden.inf.lat.evee [24](R 24.0)] osgi.wiring.package; (osgi.wiring.package=de.tu_dresden.inf.lat.evee.general.data.exceptions)] Unresolved requirements: [[evee-protege-abduction-capi [22](R 22.0)] osgi.wiring.package; (&(osgi.wiring.package=de.tu_dresden.inf.lat.evee.general.tools)(version>=0.3.0)(!(version>=1.0.0)))]
	at org.apache.felix.framework.Felix.resolveBundleRevision(Felix.java:4111) ~[org.apache.felix.main.jar:na]
	at org.apache.felix.framework.Felix.startBundle(Felix.java:2117) ~[org.apache.felix.main.jar:na]
	at org.apache.felix.framework.Felix.setActiveStartLevel(Felix.java:1371) ~[org.apache.felix.main.jar:na]
	at org.apache.felix.framework.FrameworkStartLevelImpl.run(FrameworkStartLevelImpl.java:308) [org.apache.felix.main.jar:na]
	at java.lang.Thread.run(Thread.java:745) [na:1.8.0_121]
```

The error indicates that the plugin `evee-protege-abduction-capi` cannot be loaded. The reason for that is given in the line

```
[caused by: Unable to resolve de.tu_dresden.inf.lat.evee [24](R 24.0): missing requirement [de.tu_dresden.inf.lat.evee [24](R 24.0)] osgi.wiring.package; (osgi.wiring.package=de.tu_dresden.inf.lat.evee.general.data.exceptions)]
```

which states that `de.tu_dresden.inf.lat.evee.general.data.exceptions` is needed, but cannot be found by the plugin `evee-protege-abduction-capi`. In this particular example, the missing class files are part of Evee itself. The plugin `evee-protege-abduction-capi` mentions these class files in its `Import-Package` statement, but they were not exported properly to Protégé via the `Export-Package` statement of the bundle that contains them.

Note that specifying class files in the `Import/Export/Private-Package` statement can be refined by specifying a version of the required file in the `options` mentioned above. Furthermore, the addition `resolution:=optional` can be used to resolve some difficult-to-debug cases where the `Import-Package` statement of a plugin states that a dependency is needed, but the actual class file mentioned in the statement is never actually used. Lastly, the addition `-split-package:=merge-last` states that, in case several sources for a package exist that override one another, the package of this particular bundle should be merged last, therefore overriding all others. Similarly to the `resolution:=optional` addition, this too can be used to resolve difficult cases.

### The plugin.xml

The `plugin.xml` is a collection of `extension` tags and `extension-point` tags. The `extension` tags declare plugins that are present in the bundle which hook into an extension point declared by another plugin (including Protégé, which technically is made up of a bunch of plugins itself). The `extension-point` tags define new extension points for other plugins to hook into.

In the `extension` tag, the most important values are `point` - which declare what extension-point the plugin hooks into - and `class` - which declares which java class file should be the starting point for this plugin. An instance of the plugin is created by calling the constructor of the respective Java class file mentioned in the `class` tag.

The actual extension point that a plugin hooks into is defined as `bundleSymbolicName.extensionPointId`. As an example, let's consider the plugin named "Complete Signature-Based Abduction (Lethe)", which can be found in the bundle `evee-protege-abduction-lethe` and is created by the Evee sub-module of the same name. This plugin hooks into the extension point `de.tu_dresden.inf.lat.evee.nonEntailment_explanation_service`. Here, `de.tu_dresden.inf.lat.evee` is the bundle symbolic name of the bundle `evee-protege-core` (created by the Evee sub-module of the same name), while `nonEntailment_explanation_service` is the specific extension point for non-entailment explanation services. This extension point was defined in the `plugin.xml` of the bundle `evee-protege-core`.

### Plugins vs Bundles

Below are depictions of the bundles that are created by the sub-modules of `evee-protege`, the plugins in these bundles and the extension points that these plugins hook into.

Legend:

![EveeProtegeBundlesLegend drawio](https://github.com/user-attachments/assets/6233c5a2-9c2c-477b-a27a-356b44625758)

The bundle evee-protege-core:

![EveeProtegeBundlesCore drawio](https://github.com/user-attachments/assets/8e919229-3c09-4e58-87cc-1ed32e9d9730)


Bundles providing proof services utilizing elimination proofs:

![EveeProtegeBundlesEliminationProofs drawio](https://github.com/user-attachments/assets/78fa8c77-fd3a-45c5-964e-21fa398d5431)


Bundles providing proof services using proof extractors:

![EveeProtegeBundlesProofExtractors drawio](https://github.com/user-attachments/assets/f93f58ae-4d75-400b-bd83-1016f1d6f07c)


Bundles providing non-entailment explanation services via counterexamples:

![EveeProtegeBundlesCounterexamples drawio](https://github.com/user-attachments/assets/0f4507cc-e448-454d-ac0e-4213eea75e46)


Bundles providing non-entailment explanation services via abduction:

![EveeProtegeBundlesAbduction drawio](https://github.com/user-attachments/assets/9682a229-0216-4f0e-97df-57f7a590444c)
