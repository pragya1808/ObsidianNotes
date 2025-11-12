

## *Problem statement*


## *Approach*
https://chatgpt.com/share/684ea9d6-f980-8011-a3c5-e96f66d0d55a
keep n-1 discs from source to auxiliary recursively
then keep the last disc from source to destination and print this order
then keep n-1 dic recusively from auxiliary to destination recursively
## *Code*

![[Pasted image 20241231163930.png]]

```c++
class Solution {
public:
    int towerOfHanoi(int n, int from, int to, int aux, int &counter) {
        if(n == 1){
            return ++counter;
        }
        if(n == 0){
            return counter;
        }
        towerOfHanoi(n - 1, from, aux, to, counter);
        counter++;
        towerOfHanoi(n - 1, aux, to, from, counter);
        return counter;
    }

    int towerOfHanoi(int n, int from, int to, int aux){
        int counter = 0;
        return towerOfHanoi(n, from, to, aux, counter);
    }
};

```