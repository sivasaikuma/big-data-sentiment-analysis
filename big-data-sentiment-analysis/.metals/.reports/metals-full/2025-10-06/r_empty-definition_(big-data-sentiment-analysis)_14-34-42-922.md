error id: file:///C:/Users/mahad/OneDrive/Desktop/big-data-sentiment-analysis/src/main/scala/PreprocessAmazonPolarity.scala:
file:///C:/Users/mahad/OneDrive/Desktop/big-data-sentiment-analysis/src/main/scala/PreprocessAmazonPolarity.scala
empty definition using pc, found symbol in pc: 
empty definition using semanticdb
empty definition using fallback
non-local guesses:
	 -colName.
	 -colName#
	 -colName().
	 -scala/Predef.colName.
	 -scala/Predef.colName#
	 -scala/Predef.colName().
offset: 1720
uri: file:///C:/Users/mahad/OneDrive/Desktop/big-data-sentiment-analysis/src/main/scala/PreprocessAmazonPolarity.scala
text:
```scala
import org.apache.spark.sql.SparkSession
import org.apache.spark.sql.functions._
import org.apache.spark.ml.feature.StringIndexer

val spark = SparkSession.builder()
  .appName("Preprocess CSV")
  .getOrCreate()

// Paths
val trainPath = "hdfs://localhost:9000/user/mahad/train.csv"
val testPath = "hdfs://localhost:9000/user/mahad/test.csv"
val processedTrainPath = "hdfs://localhost:9000/user/mahad/processed_train"
val processedTestPath = "hdfs://localhost:9000/user/mahad/processed_test"

// Read CSVs
val trainDF = spark.read.option("header", "true").option("inferSchema", "true").csv(trainPath)
val testDF = spark.read.option("header", "true").option("inferSchema", "true").csv(testPath)

// ===== Handling Missing Values =====

// Numeric columns: fill with median
val numericCols = trainDF.schema.fields.filter(_.dataType.simpleString.matches("int|double|float|long")).map(_.name)
var trainFilled = trainDF
var testFilled = testDF

for(colName <- numericCols) {
  val medianValue = trainDF.stat.approxQuantile(colName, Array(0.5), 0.0)(0)
  trainFilled = trainFilled.na.fill(Map(colName -> medianValue))
  testFilled = testFilled.na.fill(Map(colName -> medianValue))
}

// Categorical columns: fill with "unknown"
val categoricalCols = trainDF.schema.fields.filter(_.dataType.simpleString == "string").map(_.name)
trainFilled = trainFilled.na.fill(categoricalCols.map(c => (c, "unknown")).toMap)
testFilled = testFilled.na.fill(categoricalCols.map(c => (c, "unknown")).toMap)

// ===== Encode Categorical Columns =====
var finalTrainDF = trainFilled
var finalTestDF = testFilled

for(colName <- categoricalCols) {
  val indexer = new StringIndexer()
    .setInputCol(col@@Name)
    .setOutputCol(colName + "_index")
    .fit(finalTrainDF) // fit on train only
  finalTrainDF = indexer.transform(finalTrainDF).drop(colName)
  finalTestDF = indexer.transform(finalTestDF).drop(colName)
}

// ===== Save Processed Data to HDFS =====
finalTrainDF.write.mode("overwrite").option("header", "true").csv(processedTrainPath)
finalTestDF.write.mode("overwrite").option("header", "true").csv(processedTestPath)

spark.stop()

```


#### Short summary: 

empty definition using pc, found symbol in pc: 