本质括号串，把各个串两两拼接，对于每个拼接求其本质不同合法括号子序列个数。

对于一个给定串，求其本质不同合法括号子序列个数是容易的，可以 dp 做到 $O(n^2)$。

具体的，$f_{i,0}$ 表示当前左括号比右括号多 $i$ 个，最后一个是左括号的本质不同方案数，$f_{i,1}$ 则同理，最后一个要求是右括号。

初始时可以令 $f_{0,0}=1$，这个式子本来是没有意义的，但是可以避免一些转移的边界情况。

转移分两种分别是是 $f_{i+1,0}=f_{i,0}+f_{i,1},f_{i+1,1}=f_{i+1,1}$ 和 $f_{i-1,1}=f_{i,0}+f_{i,1},f_{i-1,0}=f_{i-1,0}$。

我们显然不能对于每个拼接都 $O(n^2)$ 求一次，考虑预处理，拼接的前半段直接保存起来即可，后半段怎么办？

考虑用同样的思路，我们最终要转移到的状态是 $f_{0,1}$，考虑可以对于每个串，预处理每个状态作为初始值传入时，最终转移到 $f_{0,1}$ 时所带的系数，求解这个只需要做上面转移的逆过程即可，设这个系数存在 $g_{i,0},g_{i,1}$ 里面。

于是对于每个拼接，答案就是 $\sum f_{i,0}g_{i,0}+f_{i,1}g_{i,1}$。

```cpp
const int N = 600 + 5, M = 20, mod = 1e9 + 7;
int n, q;
void add(int& a, const int& b){ a + b >= mod ? a += b - mod : a += b; }
vector <array <int, 2>> pre[N], suf[N];
void cul(string s, int id){
  int len = s.size();
  {
    vector <array <int, 2>> tmp(len + 1);
    tmp[0][0] = 1;
    for (auto c : s){
      int v = (c == 'L' ? 1 : -1);
      if (v == 1)
        for (int i = len - 1; i >= 0; i --)
          tmp[i + 1][0] = (tmp[i][0] + tmp[i][1]) % mod;
      else
        for (int i = 1; i <= len; i ++) 
          tmp[i - 1][1] = (tmp[i][0] + tmp[i][1]) % mod;
      pre[id] = tmp;
    }
  }
  reverse(s.begin(), s.end());
  {
    vector <array <int, 2>> tmp(len + 1);
    tmp[0][1] = 1;
    for (auto c : s){
      int v = (c == 'L' ? 1 : -1);
      if (v == 1)
        for (int i = 1; i <= len; i ++) 
          tmp[i - 1][0] = (tmp[i][0] + (i == 1) * tmp[i - 1][0]) % mod,
          tmp[i - 1][1] = (tmp[i][0] + tmp[i - 1][1]) % mod;
      else{
        for (int i = len - 1; i >= 0; i --)
          tmp[i + 1][0] = (tmp[i + 1][0] + tmp[i][1]) % mod,
          tmp[i + 1][1] = tmp[i][1];
        tmp[0][1] = 0;
      }
    }
    suf[id] = tmp;
  }
}
string s[N];
void solve(){
  cin >> n;
  for (int i = 1; i <= n; i ++){
    cin >> s[i];
    cul(s[i], i);
  }
  for (int i = 1; i <= n; i ++){
    for (int j = 1; j <= n; j ++){
      int out = 0;
      for (int k = 0; k < (int)min(pre[i].size(), suf[j].size()); k ++){
        add(out, (pre[i][k][0] * suf[j][k][0] + pre[i][k][1] * suf[j][k][1]) % mod);
      }
      cout << out << " \n"[j == n];
    }
  }
}
```
