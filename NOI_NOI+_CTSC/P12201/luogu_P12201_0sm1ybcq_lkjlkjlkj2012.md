### 前置知识
[P12200](https://www.luogu.com.cn/problem/P12200)
### 思路
首先我们观察样例，可以发现两个字符串都是由 `yln` 和 `ayl` 组成的，而 `yln` 和 `ayl` 在 $(b_1,p_1)$ 下哈希是相等的。那么我们的思路就是找到长度相同 $s_1,s_2$ 在 $(b_1,p_1)$ 下哈希相等，再用 $s_1,s_2$ 随机组成长度相同的字符串，使得两个字符串 $ans_1,ans_2$ 在 $(b_2,p_2)$ 下哈希相等，由于组成部分在 $(b_1,p_1)$ 下哈希都相等，所以 $ans_1,ans_2$ 在 $(b_1,p_1)$ 下哈希相等。
### 代码
```cpp
// Problem: P12201 Hash Killer Phantasm
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P12201
// Memory Limit: 512 MB
// Time Limit: 1000 ms
//
// Powered by CP Editor (https://cpeditor.org)

#include <bits/stdc++.h>
using namespace std;
int b1, p1, b2, p2;
int strhash(const string &s, int b, int p) {
  int val = 0;
  for (int i = 0; i < s.length(); i++)
    val = (1ll * val * b + s[i] - 'a' + 1) % p;
  return val;
}
string rdstr(int le, vector<string> v) {
  string r;
  for (int i = 1; i <= le; i++) r += v[rand() % v.size()];
  return r;
}
map<int, string> mp, mp2;
int main() {
  vector<string> abc, s1s2;
  for (int i = 0; i < 26; i++) {
    string s;
    s += (char)('a' + i);
    abc.push_back(s);
  };
  int n1 = 10, n2 = 100;
  cin >> b1 >> p1 >> b2 >> p2;
  srand(time(0));
  while (true) {
    string s = rdstr(n1, abc);
    int p = strhash(s, b1, p1);
    if (mp[p] != "") {
      s1s2.push_back(mp[p]);
      s1s2.push_back(s);
      break;
    }
    mp[p] = s;
  }
  // cout << s1s2[0] << " " << s1s2[1] << endl;
  while (true) {
    string s = rdstr(n2, s1s2);
    int p = strhash(s, b2, p2);
    if (mp2[p] != "") {
      cout << mp2[p] << endl << s;
      break;
    }
    mp2[p] = s;
  }
}
```
