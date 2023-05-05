## Evaluate your model
```java
Predictable model = //... your model (NeuralNetwork, LinearRegression, etc.)
```
**1**. Create a **TestSet** to match the trained inputs & outputs
   ```java
   Map<double[], double[]> data = new HashMap<>();
   data.put(new double[]{0.0, 0.0}, new double[]{0.0});
   data.put(new double[]{0.0, 1.0}, new double[]{1.0});
   data.put(new double[]{1.0, 0.0}, new double[]{1.0});
   data.put(new double[]{1.0, 1.0}, new double[]{0.0});
   TestSet testSet = new TestSet(data);
   ```

**2**. Evaluate
   ```java
   Evaluation eval = model.evaluate(testSet);
   ```

**3**. Print summary
   ```java
   eval.printSummary();
   ```
   
   Prints:
   ```
   Evaluation Summary of Type: (Model Type)
    Accuracy: x
    Precision: x
    Recall: x
    F1 Score: x
   ```