

## *Problem statement*
https://leetcode.com/problems/find-x-sum-of-all-k-long-subarrays-i/description/?envType=daily-question&envId=2025-11-04
## *Approach*
https://chatgpt.com/share/690a388b-e398-8011-8813-ebfa830ff50c
 **🧠 Approach Recap**
For each subarray of size `k`:
1. Maintain a frequency map of elements in the current window.
2. Sort elements by:
    - higher frequency first,
    - then higher value if frequencies are equal.
3. Pick top `x` elements and compute `sum(value × frequency)`.
4. Slide the window efficiently by updating frequencies.
![[Pasted image 20251104230538.png]]

## *Code*
```cpp
class Solution {
    public:
        vector<int> findXSum(vector<int>& nums, int k, int x) {
        int n = nums.size();
        vector<int> ans;
        unordered_map<int, int> freq;
    
        // Initialize frequency map for the first window
        for (int i = 0; i < k; i++) {
            freq[nums[i]]++;
        }
    
        // Process all windows
        for (int i = 0; i <= n - k; i++) {
            // Step 1: collect all elements into a vector for sorting
            vector<pair<int, int>> elements(freq.begin(), freq.end());
    
            // Step 2: sort by (-frequency, -value)
            sort(elements.begin(), elements.end(), [](auto &a, auto &b) {
                if (a.second == b.second)
                    return a.first > b.first; // higher value first
                return a.second > b.second;   // higher frequency first
            });
    
            // Step 3: pick top x elements and calculate x-sum
            int sum = 0, count = 0;
            for (auto &p : elements) {
                if (count == x) break;
                sum += p.first * p.second;
                count++;
            }
    
            ans.push_back(sum);
    
            // Step 4: Slide the window
            if (i + k < n) {
                int left = nums[i];
                int right = nums[i + k];
    
                // Remove outgoing element
                freq[left]--;
                if (freq[left] == 0)
                    freq.erase(left);
    
                // Add new incoming element
                freq[right]++;
            }
        }
    
        return ans;
    }
};
```



