The page contains summaries describing how to build the different Emma-related systems.

## Emma

In order to build Emma, you need to execute one of the following `mvn` commands:

```bash
# 1) build without running the tests
mvn clean package -DskipTests 
# 2) build without running the tests from emma-examples
mvn clean package
# 3) build and run the tests from emma-examples against the Native runtime
mvn clean package -PIT
# 4) build and run the tests from emma-examples against the Flink runtime
mvn clean package -PIT -Pflink
# 5) build and run the tests from emma-examples against the Spark runtime
mvn clean package -PIT -Pspark
```

## Flink

If you want to run Emma programs on the cluster with Flink, you'll have to build Flink 0.10.0 against Scala 2.11 and Hadoop 2.2.

Detailed build instructions and prerequisites can be found on [the "Build Flink" page](https://ci.apache.org/projects/flink/flink-docs-master/setup/building.html).

```bash
# Clone the upstream repository
git clone git@github.com:apache/flink.git
cd flink
git remote rename origin apache

# You can prepare the code for Scala 2.11 manually.
# > git checkout -b release-0.10.0_2.11 apache/release-0.10.0
# > ./tools/change-scala-version.sh 2.11
# > git commit -am "Switched version to Scala 2.11."

# However, the same changes can be pulled from the Stratosphere fork
git remote add stratosphere git@github.com:stratosphere/flink.git
git fetch stratosphere
git checkout -b release-0.10.0_2.11 stratosphere/release-0.10_2.11

# Build the distribution
mvn clean package -DskipTests -Pdocs-and-source
```

## Spark

Similarly, if you want to run Emma programs on the cluster with Spark, you'll have to build Spark 1.5.1 against Scala 2.11 and Hadoop 2.2.

Detailed build instructions and prerequisites can be found on [the "Building Spark" page](http://spark.apache.org/docs/latest/building-spark.html).

```bash
# You have to set JAVA_HOME in your environment 
export JAVA_HOME=/usr/lib/jvm/java-8-oracle

# Clone the upstream repository
git clone git@github.com:apache/spark.git
cd spark
git remote rename origin apache

# You can prepare the code for Scala 2.11 manually.
# > git checkout -b v1.5.1_2.11 v1.5.1
# > ./dev/change-scala-version.sh 2.11
# > git commit -am "Switched version to Scala 2.11."

# However, the same changes can be pulled from the Stratosphere fork
git remote add stratosphere git@github.com:stratosphere/spark.git
git fetch stratosphere
git checkout -b v1.5.1_2.11 stratosphere/v1.5.1_2.11

# Build the distribution
./make-distribution.sh --name hadoop2.2-scala2.11 --tgz -Pyarn -Phadoop-2.2 -Dscala-2.11
```