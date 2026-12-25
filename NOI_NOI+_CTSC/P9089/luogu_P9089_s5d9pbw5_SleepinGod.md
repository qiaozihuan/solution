考虑把所有串翻转，注意接下来的讨论都是在翻转后的基础上。

我们对这 $n$ 个被翻转后的串建立字典树。

考虑若一个串有意义当且仅当它能分成若干个模式串的前缀。

考虑对于每一个模式串中，定义 $f_i$ 表示以当前模式串的第 $i$ 个字符为结尾总共会有多少个有意义的子串。考虑定义 $dp_i$ 表示以当前第 $i$ 个字符结尾最短的是某个模式串前缀的子串长度。若存在的话 $f_i$ 应等于 $f_{i-dp_i}+1$ 否则 $f_i$ 应等于0。这里可感性理解。其实随便证一下它就出来了。

然后我们考虑如何求 $dp_i$ 你很容易发现我们可以构建ac自动机，在 $i$ 遍历到的位置不断地往上跳 $fail_x$ 直到它的 $fail_x$ 为 0 的时候就停止。

```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 1e6 + 5;

int tr[N][26], fil[N], tot, root, n, dp[N], dep[N], f[N];

void add(string s) {
  int p = root;
  for (int i = 0; i < s.size(); i++) {
    int o = s[i] - 'a';
    if (!tr[p][o]) {
      tr[p][o] = ++tot;
      dep[tot] = dep[p] + 1;
    }
    p = tr[p][o];
  }
}

string s[N];

void build() {
  queue<int> q;
  for (int i = 0; i < 26; i++) {
    if (tr[0][i]) {
      q.push(tr[0][i]);
    }
  }
  for (; !q.empty(); q.pop()) {
    int x = q.front();
    if (fil[x]) {
      dp[x] = dp[fil[x]];
    } else {
      dp[x] = dep[x];
    }
    for (int i = 0; i < 26; i++) {
      if (tr[x][i]) {
        fil[tr[x][i]] = tr[fil[x]][i];
        q.push(tr[x][i]);
      } else {
        tr[x][i] = tr[fil[x]][i];
      }
    }
  }
}

int main() {
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  cin >> n;
  for (int i = 1; i <= n; i++) {
    cin >> s[i];
    reverse(s[i].begin(), s[i].end());
    add(s[i]);
  }
  build();
  long long ans = 0;
  for (int i = 1; i <= n; i++) {
    s[i] = " " + s[i];
    f[0] = 0;
    for (int x = 0, j = 1; j < s[i].size(); j++) {
      x = tr[x][s[i][j] - 'a'];
      f[j] = f[j - dp[x]] + 1;
      ans += f[j];
    }
  }
  cout << ans;
  return 0;
}
