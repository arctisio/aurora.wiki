## Build your Decision Tree
The Decision Tree is built by passing a list of maps as the training data, with each map representing a single instance in the dataset. The target attribute is also specified.
```java
DecisionTree<String> tree = new DecisionTree<>(data, targetAttribute);
```
Or construct an empty **DecisionTree**:
```java
DecisionTree<String> tree = new DecisionTree<>();
```

## Train your Decision Tree
```java
tree.train(data, targetAttribute);
```

## Predict
```java
String prediction = tree.predict(instance);
```

## Example of using a Decision Tree in NLP
```java
List<Map<String, String>> instance = new ArrayList<>();
Map<String, String> data = new HashMap<>();
for (MessageNode node : nodes) {
  if (nodes.size() == i + 1) break; // no next node

  MessageNode nextNode = nodes.get(i + 1);
  String word = node.content;
  String reply = nextNode.content;

  data.put(word, reply);
  i++;
}
instance.add(data);
tree.train(instance, "your_target_here");
```