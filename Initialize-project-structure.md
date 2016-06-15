1. Open IntelliJ IDEA
1. Create new SBT project
1. Add following dependencies to `build.sbt`

  ```sbt
  libraryDependencies ++= Seq(
    "javax.servlet" % "javax.servlet-api" % "3.1.0" % "provided",
    "org.scalatra" %% "scalatra" % "2.4.0"
  )
  ```
1. Open terminal
1. Run `sbt` command and wait until download completed

  ```bash
  $ sbt
  ```
1. To exit sbt type `exit` command

  ```
  > exit
  ```