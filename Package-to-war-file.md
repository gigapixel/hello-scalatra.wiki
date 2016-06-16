1. To package your app to war file, run following sbt command

  ```
  > package
  ```
2. It will create the war file in `target/scala-2.11/<name>_2.11-<version>.war`, `<name>` and `<version>` is configuration in `build.sbt` file
3. To cleanup files in target directory, run following sbt command

  ```
  > clean
  ```

4. Add following config to `build.sbt` for more convenience package path and filename

  ```sbt
  crossPaths := false
  artifactName := {(version: ScalaVersion, module: ModuleID, artifact: Artifact) =>
    s"${artifact.name}.${artifact.extension}"
  }
  ```