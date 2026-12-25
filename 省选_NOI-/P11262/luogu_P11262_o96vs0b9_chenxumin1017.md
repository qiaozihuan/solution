暴力四维莫队。

维护一个桶 $cnt$，$cnt_i$ 表示 $i$ 在 $[a_{l_1},a_{l_1 + 1},\cdots,a_{r_1}]$ 的出现次数减去 $i$ 在 $[a_{l_2},a_{l_2 + 1},\cdots,a_{r_2}]$ 的出现次数。

两序列相似时 $cnt$ 中一定有 $1$ 个 $-1$ 和 $1$ 个 $1$，其余全是 $0$，只有这时 $(\sum\limits^{V}_{i = 1} \lvert cnt_i \rvert) = 2$，我们的莫队只要维护 $\sum\limits^{V}_{i = 1} \lvert cnt_i \rvert$ 就可以了。

记得要离散化。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e5 + 5;
int n, m, a[N], B, ans, anss[N], vis[N];
struct Node{
  int l, r, l2, r2, id;
}b[N];
bool cmp(Node i, Node j){
  if(i.l / B == j.l / B){
    if(i.r / B == j.r / B){
      if(i.l2 / B == j.l2 / B){
        return i.r2 < j.r2;
      }
      return i.l2 < j.l2;
    }
    return i.r < j.r;
  }
  return i.l < j.l;
}
void add(int x){
  ans += (vis[x] < 0 ? -1 : 1);
  vis[x]++;
}
void del(int x){
  ans += (vis[x] > 0 ? -1 : 1);
  vis[x]--;
}
void add2(int x){
  ans += (vis[x] > 0 ? -1 : 1);
  vis[x]--;
}
void del2(int x){
  ans += (vis[x] < 0 ? -1 : 1);
  vis[x]++;
}
int read(){
  int k = 0, f = 1;
  char c = getchar();
  while(c < '0' || c > '9'){
    if(c == '-')f = -1;
    c = getchar();
  }
  while(c >= '0' && c <= '9')k = k * 10 + c - '0', c = getchar();
  return k * f;
}
signed main(){
  n = read(), m = read();
  B = pow(n, 0.75);
  vector<int> v;
  for(int i = 1; i <= n; i++){
    a[i] = read();
    v.push_back(a[i]);
  }
  sort(v.begin(), v.end());
  for(int i = 1; i <= n; i++)a[i] = lower_bound(v.begin(), v.end(), a[i]) - v.begin() + 1;
  for(int i = 1; i <= m; i++){
    b[i].l = read();
    b[i].r = read();
    b[i].l2 = read();
    b[i].r2 = read();
    b[i].id = i;
  }
  sort(b + 1, b + m + 1, cmp);
  int l = 1, r = 0, l2 = 1, r2 = 0;
  for(int i = 1; i <= m; i++){
    while(l > b[i].l)add(a[--l]);
    while(r < b[i].r)add(a[++r]);
    while(l < b[i].l)del(a[l++]);
    while(r > b[i].r)del(a[r--]);
    while(l2 > b[i].l2)add2(a[--l2]);
    while(r2 < b[i].r2)add2(a[++r2]);
    while(l2 < b[i].l2)del2(a[l2++]);
    while(r2 > b[i].r2)del2(a[r2--]);
    anss[b[i].id] = ans;
  }
  for(int i = 1; i <= m; i++)(anss[i] == 2 ? (putchar('D'), putchar('A')) : (putchar('N'), putchar('E'))), putchar('\n');
  return 0;
}
```
