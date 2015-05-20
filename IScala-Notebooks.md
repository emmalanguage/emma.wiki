#Using Emma with IScala notebooks

![IScala notebook with Emma](https://github.com/fschueler/emma/blob/documentation/docs/img/notebook.png?raw=true)

[IScala notebooks](https://github.com/mattpap/IScala) can be used for a quick and simple demonstration of the Emma API.

This page contains the instructions to set up a Scala kernel and connect a notebook to it.

###Compile IScala with Scala 2.11.6
Emma requires Scala 2.11.6 - so far the IScala binaries are only distributed with Scala 2.11.2.
This section describes how to set up IScala and use it with local Emma dependencies.

Get the IScala files from Github:

```
git clone https://github.com/mattpap/IScala.git 
```

Change the Scala Version in the file `project/Build.scala` from `2.11.2` to `2.11.6`

```scala
 object IScalaBuild extends Build {
    override lazy val settings = super.settings ++ Seq(
        organization := "org.refptr.iscala",
        name := "IScala",
        version := "0.3-SNAPSHOT",
        description := "Scala-language backend for IPython",
        homepage := Some(url("http://iscala.github.io")),
        licenses := Seq("MIT-style" -> url("http://www.opensource.org/licenses/mit-license.php")),
        scalaVersion := "2.11.2",
        crossScalaVersions := Seq("2.10.4", "2.11.2"), // change this to 2.11.6
        ...
```

Now we can just follow the install instructions from [here](https://github.com/mattpap/IScala):

Run sbt in the project's main folder:

```bash
/IScala$ sbt 
...
refptr (IScala)> compile
...
refptr (IScala)> assembly
```

This creates the following three programs that can be used as simple starting points (and are equivalent to the Python-versions)

```
IScala/target/scala-2.11/bin/
├── console
├── notebook
└── qtconsole
```

We can now use IScala together with our local Emma classes by starting a notebook together with the additional classpath:

```
bin/notebook -c /path/to/emma-language/classes -c /path/to/emma-common/classes
```

This should fire up an IScala notebook in your Browser. Now you can import the Emma API and start exploring! 
The `IScala/examples` folder contains a larger example notebook, demonstrating some of the powerful features.
