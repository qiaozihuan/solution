# 构造矩阵

## 题目大意
构造一个 $n \times m$ 的 $01$ 矩阵，满足每行 $1$ 的个数分别为 $r_1, r_2, \ldots, r_n$，每列 $1$ 的个数分别为 $c_1, c_2, \ldots, c_m$。要求矩阵的字典序最小（按行优先比较）。

## 算法思路
本题采用贪心算法，从左到右、从上到下依次决定每个位置填 $0$ 还是 $1$。对于每个位置 $(i, j)$，优先尝试填 $0$，并检查填 $0$ 后剩余部分能否满足行列约束。如果可行则填 $0$，否则填 $1$。

检查可行性的方法基于 Gale-Ryser 定理的条件，同时考虑当前行列的特殊限制：
1. 检查当前行 $i$ 的需求是否超过剩余列数。
2. 检查当前列 $j$ 的需求是否超过剩余行数。
3. 检查其他行和列的需求是否超过其最大可能值。
4. 模拟当前行分配后，使用 Gale-Ryser 条件检查剩余矩阵的可行性。

## 复杂度分析
- 时间复杂度：主算法需要处理 $O(nm)$ 个位置，每次检查可行性需 $O(nm)$ 时间，总时间复杂度为 $O(n^2m^2)$，在 $n, m \leq 100$ 时可行。
- 空间复杂度：$O(nm)$，用于存储矩阵和行列需求。

## 代码实现
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <functional>

using namespace std;

int n, m;
int r[105], c[105];
int mat[105][105];

bool check(int i, int j) {
    if (r[i] > m - j - 1) return false;
    if (c[j] > n - i - 1) return false;
    
    for (int k = i + 1; k < n; k++) {
        if (r[k] > m) return false;
    }
    
    for (int l = 0; l < m; l++) {
        if (l < j) {
            if (c[l] > n - i - 1) return false;
        } else if (l > j) {
            if (c[l] > n - i) return false;
        }
    }
    
    vector<int> temp_c;
    for (int l = j + 1; l < m; l++) {
        temp_c.push_back(c[l]);
    }
    sort(temp_c.begin(), temp_c.end(), greater<int>());
    
    for (int l = 0; l < r[i]; l++) {
        if (l < temp_c.size()) {
            if (temp_c[l] <= 0) return false;
            temp_c[l]--;
        } else {
            return false;
        }
    }
    
    vector<int> new_c;
    for (int l = 0; l < j; l++) {
        new_c.push_back(c[l]);
    }
    new_c.push_back(c[j]);
    for (int val : temp_c) {
        new_c.push_back(val);
    }
    
    vector<int> new_r;
    for (int k = i + 1; k < n; k++) {
        new_r.push_back(r[k]);
    }
    
    int sum_r = 0, sum_c = 0;
    for (int val : new_r) sum_r += val;
    for (int val : new_c) sum_c += val;
    if (sum_r != sum_c) return false;
    
    sort(new_r.begin(), new_r.end(), greater<int>());
    sort(new_c.begin(), new_c.end(), greater<int>());
    
    int len_r = new_r.size();
    int len_c = new_c.size();
    int prefix = 0;
    for (int k = 0; k < len_r; k++) {
        prefix += new_r[k];
        int sum_min = 0;
        for (int l = 0; l < len_c; l++) {
            sum_min += min(new_c[l], k + 1);
        }
        if (prefix > sum_min) return false;
    }
    return true;
}

int main() {
    cin >> n >> m;
    for (int i = 0; i < n; i++) {
        cin >> r[i];
    }
    for (int j = 0; j < m; j++) {
        cin >> c[j];
    }
    
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) {
            if (check(i, j)) {
                mat[i][j] = 0;
            } else {
                mat[i][j] = 1;
                r[i]--;
                c[j]--;
            }
        }
    }
    
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) {
            cout << mat[i][j];
        }
        cout << endl;
    }
    return 0;
}
```

## 注意事项
- 本题假设输入数据有解，无需处理无解情况。
- 检查函数中的模拟分配选择需求最大的列进行减少，以确保条件最易满足。
- 使用 Gale-Ryser 定理条件时需对行列需求排序后检查。
