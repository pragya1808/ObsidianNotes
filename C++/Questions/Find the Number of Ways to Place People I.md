

## *Problem statement*
https://leetcode.com/problems/number-of-people-aware-of-a-secret/description/?envType=daily-question&envId=2025-09-09 
## *Approach*
https://www.youtube.com/watch?v=CWDQJGaN1gY

https://youtu.be/f7iKx5lpqJ8?si=eXU4l3DkG_LIdXK3
## *Code*
brute force

```cpp
class Solution {
public:
    int numberOfPairs(vector<vector<int>>& points) {
        sort(points.begin(), points.end(), [](const auto &a, const auto &b) { return a[0] == b[0] ? a[1] > b[1] : a[0] < b[0]; });

        int res = 0, n = points.size();
        for (int i = 0; i < n; i++)
        {
            int b = points[i][1], last = -1;
            for (int j = i + 1; j < n; j++)
            {
                int a = points[j][1];
                if (a <= b && a > last)
                {
                    last = a;
                    ++res;
                }
            }
        }

        return res;
    }
};
```
optimised code

```cpp
class Solution {
public:
    int numberOfPairs(vector<vector<int>>& points) {
        // Sort points by x-coordinate (ascending), and if x-coordinates are equal,
        // sort by y-coordinate (descending)
        sort(points.begin(), points.end(), [](const vector<int>& a, const vector<int>& b) {
            return a[0] < b[0] || (a[0] == b[0] && a[1] > b[1]);
        });
      
        int pointCount = points.size();
        int validPairs = 0;
      
        // For each point as the potential top-left corner
        for (int i = 0; i < pointCount; ++i) {
            int topLeftY = points[i][1];
            int highestBottomRightY = INT_MIN;
          
            // Check all points to the right as potential bottom-right corners
            for (int j = i + 1; j < pointCount; ++j) {
                int bottomRightY = points[j][1];
              
                // Valid pair if:
                // 1. Bottom-right Y is less than or equal to top-left Y
                // 2. Bottom-right Y is higher than any previous valid bottom-right Y
                //    (ensures no points exist inside the rectangle)
                if (highestBottomRightY < bottomRightY && bottomRightY <= topLeftY) {
                    highestBottomRightY = bottomRightY;
                    ++validPairs;
                }
            }
        }
      
        return validPairs;
    }
};
```





```cpp
class Solution {
public:
    int numberOfPairs(vector<vector<int>>& points) {
        // Sort points by x-coordinate (ascending), and if x-coordinates are equal,
        // sort by y-coordinate (descending)
        sort(points.begin(), points.end(), [](const vector<int>& a, const vector<int>& b) {
            return a[0] < b[0] || (a[0] == b[0] && a[1] > b[1]);
        });
      
        int pointCount = points.size();
        int validPairs = 0;
      
        // For each point as the potential top-left corner
        for (int i = 0; i < pointCount; ++i) {
            int topLeftY = points[i][1];
            int highestBottomRightY = INT_MIN;
          
            // Check all points to the right as potential bottom-right corners
            for (int j = i + 1; j < pointCount; ++j) {
                int bottomRightY = points[j][1];
              
                // Valid pair if:
                // 1. Bottom-right Y is less than or equal to top-left Y
                // 2. Bottom-right Y is higher than any previous valid bottom-right Y
                //    (ensures no points exist inside the rectangle)
                if (highestBottomRightY < bottomRightY && bottomRightY <= topLeftY) {
                    highestBottomRightY = bottomRightY;
                    ++validPairs;
                }
            }
        }
      
        return validPairs;
    }
};
```