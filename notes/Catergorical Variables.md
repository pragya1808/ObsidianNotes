3. [Categorical Variables](https://www.kaggle.com/code/alexisbcook/categorical-variables#Example)
 To calculate how many entries are added to the dataset through the one-hot encoding, begin by calculating how many entries are needed to encode the categorical variable (by multiplying the number of rows by the number of columns in the one-hot encoding). Then, to obtain how many entries are **added** to the dataset, subtract the number of entries in the original column.

![[Pasted image 20250726135226.png]]
![[Pasted image 20250726135242.png]]
This is explaining a common problem that occurs when using **ordinal encoding** on categorical variables in machine learning.
## **What Ordinal Encoding Does**
Ordinal encoding converts categorical text values into integers. For example:
- "Good" → 1
- "Better" → 2
- "Best" → 3
## **The Problem**
When you fit an ordinal encoder on training data, it only "learns" about the categorical values it sees in that training set. If the validation (or test) data contains categorical values that weren't present in the training data, the encoder doesn't know how to handle them and throws an error.
## **Concrete Example**
Let's say you have a "Condition2" column:
**Training data contains:**
- "Norm"
- "Feedr"
- "Artery"
**Validation data contains:**
- "Norm" ✓ (encoder knows this)
- "Feedr" ✓ (encoder knows this)
- "RRAn" ❌ (encoder has never seen this!)
- "RRNn" ❌ (encoder has never seen this!)
## **Why This Happens**
When you randomly split your data into training/validation sets, some categorical values might only appear in the validation set by chance. The ordinal encoder fitted on training data has no way to encode these "unseen" values.
## **Solutions**
1. **Use a different encoding method** (like one-hot encoding with `handle_unknown='ignore'`)
2. **Ensure all categorical values appear in training data**
3. **Use an encoder that can handle unknown categories** (like `OrdinalEncoder(handle_unknown='use_encoded_value', unknown_value=-1)`)
This is why the exercise is teaching you about this limitation - it's a real-world problem you'll encounter when working with categorical data!

![[Pasted image 20250726135558.png]]
![[Pasted image 20250726140330.png]]
