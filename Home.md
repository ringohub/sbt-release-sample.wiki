## `-Drelease.bump` でリリースバンプを指定（使いドコロある？）

```
  val releaseBump = Option(System.getProperty("release.bump").capitalize) match {
    case Some("Major") => Major
    case Some("Minor") => Minor
    case Some("Bugfix") => Bugfix
    case Some("Next") => Next
    case _ => default
  }
```

## `-Drelease.type` でリリースタイプを指定（実験中）

```
  val releaseType: (String) => String = (ver: String) =>
    Option(System.getProperty("release.type").capitalize) match {
      case Some("Major") =>
        val x = sbtrelease.Version(ver).map(_.bumpMajor).map(_.withoutQualifier.string).getOrElse(sbtrelease.versionFormatError)
        println(s"Major: ${x}")
        x
      case Some("Minor") =>
        val x = sbtrelease.Version(ver).map( v => if (v.minor.isEmpty) v.copy(minor = Option(1)) else v).map(_.withoutQualifier.string).getOrElse(sbtrelease.versionFormatError)
        println(s"Minor: ${x}")
        x
      case Some("Bugfix") =>
        val x = sbtrelease.Version(ver).map( v => if (v.bugfix.isEmpty) v.copy(bugfix = Option(1)) else v).map(_.withoutQualifier.string).getOrElse(sbtrelease.versionFormatError)
        println(s"Bugifx: ${x}")
        x
      case _ =>
        val x = sbtrelease.Version(ver).map{ v =>
          if(v.bugfix == Option(0)) v.copy(bugfix = None) else v
        }.map(_.bump).map(_.withoutQualifier.string).getOrElse(sbtrelease.versionFormatError)
        println(s"Next: ${x}")
        x
    }
```

## `-Drelease.version` でバージョン指定

```
  val rv: (String) => String = (ver: String) => Option(System.getProperty("release.version")).getOrElse(
    sbtrelease.Version(ver).map(_.withoutQualifier.string).getOrElse(sbtrelease.versionFormatError)
  )
```