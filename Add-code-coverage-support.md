We will use [scoverage](https://github.com/scoverage/sbt-scoverage) to generate code coverage report

1. Add sbt-scoverage plugin to `plugins.sbt`

  ```sbt
  addSbtPlugin("org.scoverage" % "sbt-scoverage" % "1.3.5")
  ```

1. Enable code coverage support in build.sbt

  ```sbt
  coverageEnabled := true
  ```

1. Run unit test

  ```sh
  > ;clean ;test
  ```

1. Generate code coverage report with following command

  ```sh
  > coverageReport
  ```

1. Code coverage report will create in `target/scoverage-report/index.html`