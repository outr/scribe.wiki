Frequently Asked Questions and Quick Tips:
* How do I install Scribe to replace `System.out` and `System.err`?
  ```scala
  scribe.Logger.system.redirect()
  ```
* How do I install Scribe as a java.util.logging (JUL) implementation?
  ```scala
  scribe.Logger.system.installJUL()
  ```
* How do I use the Scribe with Cats Effect?
  First, you must ensure you've added the dependency `scribe-cats`.

  Second, a simple import can give you access:
  ```scala
  import scribe.cats.{io => logger}
  ```

  Finally, to use the logging:
  ```scala
  logger.info("Hello, Effects!")  // Returns IO[Unit]
  ```
  For more information, see the [Cats Effect Wiki Page](https://github.com/outr/scribe/wiki/Cats-Effect-Support)