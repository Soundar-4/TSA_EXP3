# Ex.No: 03   COMPUTE THE AUTO FUNCTION(ACF)
Date: 5/12/2026

### AIM:
To Compute the AutoCorrelation Function (ACF) of the data for the first 35 lags to determine the model
type to fit the data.
### ALGORITHM:
1. Import the necessary packages
2. Find the mean, variance and then implement normalization for the data.
3. Implement the correlation using necessary logic and obtain the results
4. Store the results in an array
5. Represent the result in graphical representation as given below.
### PROGRAM:
```

import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# Import the dataset
data = pd.read_csv("climate.csv", sep=r'\s+')

# Extract mean temperature column
x = data['meantemp(Y)'].values

# Pre-allocate autocorrelation table
lags = 35
acf = np.zeros(lags + 1)

# Mean
mean = np.mean(x)

# Variance
variance = np.var(x)

# Normalized data
normalized_data = x - mean

# Denominator
denominator = np.sum(normalized_data ** 2)

# Go through lag components one-by-one
for lag in range(lags + 1):
    numerator = np.sum(
        normalized_data[:len(x)-lag] *
        normalized_data[lag:]
    )
    acf[lag] = numerator / denominator

# Display mean and variance
print("Mean:", mean)
print("Variance:", variance)

# Display ACF values
print("\nAutocorrelation Values:")
for i in range(lags + 1):
    print("Lag", i, ":", acf[i])

# Display the graph
plt.figure(figsize=(10, 5))
plt.stem(range(lags + 1), acf)

plt.title("Autocorrelation Function (ACF)")
plt.xlabel("Lags")
plt.ylabel("Autocorrelation")
plt.grid(True)
plt.xticks(range(0, 36, 1))
plt.show()

```


### OUTPUT:
<img width="543" height="687" alt="image" src="https://github.com/user-attachments/assets/f5d3f0ad-7853-4b94-8448-518b88a901a6" />


<img width="913" height="466" alt="image" src="https://github.com/user-attachments/assets/0d57399f-e035-459e-9e46-10a9f34080e9" />


### RESULT:
        Thus we have successfully implemented the auto correlation function in python.
