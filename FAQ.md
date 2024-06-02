Frequently Asked Questions and Quick Tips:
* How do I install Scribe to replace `System.out` and `System.err`?
  ```scala
  scribe.Logger.system.redirect()
  ```
* How do I install Scribe as a java.util.logging (JUL) implementation?
  ```scala
  scribe.Logger.system.installJUL()
  ```