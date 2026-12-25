考虑普通的贪心。我们将前面未被使用的左括号全部放入一个大根堆，每碰到一个右括号 $x$ 贪心的选择一个最大的左括号 $y$ 与它匹配，若 $c_x + c_y > 0$ 那么我们就选择并把这个左括号丢掉否则啥都不干。

考虑这个贪心有什么问题？如果后面存在一个右括号 $z$ 会出现选 $x$ 和 $z$ 比选 $x$ 和 $y$ 更优的情况。故这种选择我们记为丢掉 $y$ 加入 $z$ 故可以把这个选择看为将 $z$ 与一个价值为 $-c_y$ 的左括号匹配。

会不会存在一种情况使得我们会不选 $z$ 呢，很明显是不会的。此处读者自证不难。

---

```cpp
#include <bits/stdc++.h>

using namespace std;

const long long N = 3e5 + 5;

long long n, ans, a[N];

string s;

priority_queue<long long> pq;

int main() {
  cin >> n >> s;
  s = " " + s;
  for (long long i = 1; i <= n; i++) {
    cin >> a[i];
  }
  for (long long i = 1; i <= n; i++) {
    if (s[i] == '(') {
      pq.push(a[i]);
    } else {
      if (!pq.empty()) {
        long long x = pq.top();
        if (x + a[i] > 0) {
          ans += x + a[i];
          pq.pop();
          pq.push(-a[i]);
        } 
      }
    }
  }
  cout << ans;
  return 0;
}
