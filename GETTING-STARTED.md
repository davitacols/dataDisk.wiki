## Creating a DataPipeline

To get started with dataDisk, you'll typically create a DataPipeline to define a sequence of data processing tasks. Each task can be a transformation or a validation.

```python
from dataDisk import DataPipeline, Transformation, Validator

# Define custom transformation functions
def double(x):
    return x * 2

def square(x):
    return x ** 2

# Define custom validation function
def is_even(x):
    return x if x % 2 == 0 else None

# Create a DataPipeline
pipeline = DataPipeline()
pipeline.add_task(Transformation(double))
pipeline.add_task(Transformation(square))
pipeline.add_task(Validator(is_even))

# Process data through the pipeline
data = [1, 2, 3, 4, 5]
result = pipeline.process(data)
print(result)
