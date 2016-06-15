To start our API on development server we need to add [xsbt-web-plugin](https://github.com/earldouglas/xsbt-web-plugin) to our project

1. Add following line to `project/plugins.sbt` 
  ```sbt
  addSbtPlugin("com.earldouglas" % "xsbt-web-plugin" % "2.1.0")
  ```

1. Run `sbt` command again and wait until download complete
1. Add following line to `build.sbt`
  ```sbt
  enablePlugins(TomcatPlugin)
  ```

1. Start server with following command
  ```
  > tomcat:start
  ```

1. To stop server use following command
  ```
  > tomcat:stop
  ```

1. The plugin run Tomcat v7.0.34.1 by default. To use a different version, add following line in `build.sbt`

  ```sbt
  containerLibs in Tomcat := Seq(
    "com.github.jsimone" % "webapp-runner" % "8.0.33.0" intransitive()
  )
  ```