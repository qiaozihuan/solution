**这是官方题解的 AI 中文翻译**

这个问题可以使用分块来解决。为了简化问题，假设 $N$ 是一个完全平方数（即 $\sqrt{N}$ 为整数），设 $k = \sqrt{N}$。  

首先，我们需要为每个字符串 $A, B, C$ 创建 $k$ 个分块（block），每个分块的长度也为 $k$。设 $a$ 为字符串 $A$ 的分块，记 $a_i$ 为 $A$ 的第 $i$ 个分块，包含子串 $A_{(i-1)\cdot k + 1} ... A_{i \cdot k}$，$b$ 和 $c$ 类似。  

核心思想是将每个大小为 $k$ 的分块用一个整数表示，这样可以轻松与同一索引下的其他字符串分块进行比较。计算、比较和维护这些整数每个索引 $i$ 的复杂度为 $O(\sqrt{N})$。  

对于每个索引 $i$，设 $ra_i, rb_i, rc_i$ 分别为 $a_i, b_i, c_i$ 的排序排名。例如，若 $a_i = \text{MMM}, b_i = \text{DDD}, c_i = \text{RRR}$，则排序为 $b_i < a_i < c_i$，所以 $ra_i = 2, rb_i = 1, rc_i = 3$。这些值每个索引 $i$ 的计算复杂度为 $O(\sqrt{N})$。  

对于每个查询 $\langle l, r \rangle$，我们希望用一个更短的对象（长度 $O(\sqrt{N})$ 的整数向量）表示长度为 $O(N)$ 的子串。查询中的目标子串最多包含三部分：头部（0 或多字符）、主体（0 或多分块）和尾部（0 或多字符）。对于主体部分，每个分块用其排名表示；头尾部分每个字符直接用整数表示，例如 `z` 对应 25。由于三部分的大小均为 $O(\sqrt{N})$，复制操作复杂度为 $O(\sqrt{N})$。  

对三部分共 $O(\sqrt{N})$ 个元素排序，复杂度为 $O(\sqrt{N})$。然后在替换操作中，需维护 $a_i, b_i, c_i, ra_i, rb_i, rc_i$ 的新顺序。头尾部分字符可手动交换，每个字符串最多两个分块被部分更新，需要重新计算该分块排名，因此替换操作复杂度为 $O(\sqrt{N})$。  

该方法使每个查询操作复杂度为 $O(\sqrt{N})$，因此总复杂度为 $O(Q \sqrt{N})$。  

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 100000;
const int SQRT = 400;

int rnk[3][N / SQRT + 5];
string str[3][N / SQRT + 5];

void convertToNumber(int block) {
  vector<int> idx(3);
  iota(begin(idx), end(idx), 0);
  sort(idx.begin(), idx.end(), [&](const int &l, const int &r) {
    return str[l][block] < str[r][block];
  });

  int sz = 0;
  rnk[idx[0]][block] = sz;
  for (int i = 1; i < 3; i++) {
    if (str[idx[i]][block] != str[idx[i - 1]][block]) sz++;
    rnk[idx[i]][block] = sz;
  }
}

vector<vector<int>> getNumbers(int _l, int _r) {
  vector<vector<int>> numbers;
  for (int i = 0; i < 3; i++) {
    int l = _l, r = _r;
    vector<int> num;
    while (l % SQRT != 0 && l <= r) {
      num.push_back(str[i][l / SQRT][l % SQRT] - 'a');
      l++;
    }
    while (l + SQRT <= r) {
      num.push_back(rnk[i][l / SQRT]);
      l += SQRT;
    }
    while (l <= r) {
      num.push_back(str[i][l / SQRT][l % SQRT] - 'a');
      l++;
    }
    numbers.emplace_back(num);
  }
  return numbers;
}

vector<int> getRank(int _l, int _r) {
  auto numbers = getNumbers(_l, _r);

  vector<int> rnk(3);
  iota(begin(rnk), end(rnk), 0);
  sort(rnk.begin(), rnk.end(),
       [&](const int &l, const int &r) { return numbers[l] < numbers[r]; });

  return rnk;
}

void charSwap(int idx, const vector<int> &r) {
  char tmp[3];
  for (int i = 0; i < 3; i++) {
    tmp[i] = str[i][idx / SQRT][idx % SQRT];
  }
  for (int i = 0; i < 3; i++) {
    str[i][idx / SQRT][idx % SQRT] = tmp[r[i]];
  }
}

void stringSwap(int idx, const vector<int> &r) {
  string tmp[3];

  int tmp_rnk[3];
  for (int i = 0; i < 3; i++) {
    tmp[i].swap(str[i][idx]);
    tmp_rnk[i] = rnk[i][idx];
  }
  for (int i = 0; i < 3; i++) {
    str[i][idx].swap(tmp[r[i]]);
    rnk[i][idx] = tmp_rnk[r[i]];
  }
}

void swapBasedonRank(int _l, int _r, const vector<int> &rnk) {
  int l = _l, r = _r;
  while (l % SQRT != 0 && l <= r) {
    charSwap(l, rnk);
    l++;
  }
  while (l + SQRT <= r) {
    stringSwap(l / SQRT, rnk);
    l += SQRT;
  }
  while (l <= r) {
    charSwap(l, rnk);
    l++;
  }

  convertToNumber(_l / SQRT);
  convertToNumber(_r / SQRT);
}

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  int n, q;
  cin >> n >> q;
  for (int i = 0; i < 3; i++) {
    for (int idx = 0; idx < n; idx++) {
      char c;
      cin >> c;
      str[i][idx / SQRT] += c;
    }
  }

  for (int idx = 0; idx < n; idx += SQRT) {
    convertToNumber(idx / SQRT);
  }

  for (int t = 0; t < q; t++) {
    int l, r;
    cin >> l >> r;
    l--, r--;

    auto rnk = getRank(l, r);
    swapBasedonRank(l, r, rnk);
  }

  for (int i = 0; i < 3; i++) {
    for (int idx = 0; idx < n; idx += SQRT) {
      cout << str[i][idx / SQRT];
    }
    cout << '\n';
  }
  return 0;
}
```
