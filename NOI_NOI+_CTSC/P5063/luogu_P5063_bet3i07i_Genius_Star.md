简单题。

### 思路：

首先有一个关键性质，线段树上所有结点的长度种类数只有最多 $2 \log n$ 个，所以可以按照长度来维护所有区间。

具体的，相当于若干长度相同的区间组成的序列，进去区间加（对于每个点加的是与操作区间的交），然后区间 rank 类型的操作，显然可以分块后每个块暴力排序重构去做，查询的时候二分即可。

分析下时间复杂度，对于一个大小为 $siz$ 的序列，时间复杂度是 $O(siz \sqrt{siz} \log siz)$，而 $\sum siz \le 4n$，所以总复杂度是 $O(n \sqrt n \log n)$ 的，可以轻松通过。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
const int N = 1e5 + 10;
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
struct Ques{
    int op, l, r, a;
}Q[N];
int n, m;
int ans[N];
vector<int> V[N];
inline void build(int l, int r){
    V[r - l + 1].push_back(l);
    if(l == r)
      return ;
    int mid = (l + r) >> 1;
    build(l, mid);
    build(mid + 1, r);
}
inline int getw(int l1, int r1, int l2, int r2){
    return max(min(r1, r2) - max(l1, l2) + 1, 0);
}
int Len, t, k;
int l[N], r[N], A[N], L[N], R[N];
ll s[N], ss[N], tag[N];
inline void init(int id){
    for(int i = L[id]; i <= R[id]; ++i)
      ss[i] = s[i];
    sort(ss + L[id], ss + R[id] + 1);
}
inline void update(int ql, int qr, int rl, int rr, int v){
    int x = A[ql], y = A[qr];
    if(x == y){
        for(int i = ql; i <= qr; ++i)
          s[i] += 1ll * v * getw(l[i], r[i], rl, rr);
        init(x);
    }
    else{
        for(int i = ql; i <= R[x]; ++i)
          s[i] += 1ll * v * getw(l[i], r[i], rl, rr);
        init(x);
        for(int i = L[y]; i <= qr; ++i)
          s[i] += 1ll * v * getw(l[i], r[i], rl, rr);
        init(y);
        for(int i = x + 1; i <= y - 1; ++i)
          tag[i] += 1ll * v * Len;
    }
}
inline int ask(int ql, int qr, int rl, int rr, ll v){
    int x = A[ql], y = A[qr];
    int sum = 0;
    if(x == y){
        for(int i = ql; i <= qr; ++i)
          if(getw(l[i], r[i], rl, rr) == Len && s[i] + tag[x] <= v)
            ++sum;
    }
    else{
        for(int i = ql; i <= R[x]; ++i)
          if(getw(l[i], r[i], rl, rr) == Len && s[i] + tag[x] <= v)
            ++sum;
        for(int i = L[y]; i <= qr; ++i)
          if(getw(l[i], r[i], rl, rr) == Len && s[i] + tag[y] <= v)
            ++sum;
        for(int i = x + 1; i <= y - 1; ++i)
          sum += upper_bound(ss + L[i], ss + R[i] + 1, v - tag[i]) - (ss + L[i]);
    }
    return sum;
}
inline void solve(int len){
    if(V[len].empty())
      return ;
    Len = len;
    int siz = V[len].size();
    t = sqrt(siz), k = (siz + t - 1) / t;
    for(int i = 1; i <= siz; ++i){
        l[i] = V[len][i - 1], r[i] = l[i] + len - 1;
        // cerr << "init: " << l[i] << ' ' << r[i] << '\n';
        A[i] = (i - 1) / t + 1;
        s[i] = 0;
    }
    for(int i = 1; i <= k; ++i){
        L[i] = R[i - 1] + 1;
        R[i] = i * t;
        tag[i] = 0;
    }
    R[k] = min(R[k], siz);
    for(int i = 1; i <= k; ++i)
      init(i);
    for(int i = 1; i <= m; ++i){
        int ql = lower_bound(r + 1, r + siz + 1, Q[i].l) - r;
        int qr = upper_bound(l + 1, l + siz + 1, Q[i].r) - (l + 1);
        // cerr << "ask: " << ql << ' ' << qr << '\n';
        if(ql > qr || ql > siz || qr < 1)
          continue;
        if(Q[i].op == 1)
          update(ql, qr, Q[i].l, Q[i].r, Q[i].a);
        else
          ans[i] += ask(ql, qr, Q[i].l, Q[i].r, Q[i].a);
    }
}
int main(){
    n = read(), m = read();
    for(int i = 1; i <= m; ++i)
      Q[i] = {(int)read(), (int)read(), (int)read(), (int)read()};
    build(1, n);
    for(int len = 1; len <= n; ++len)
      solve(len);
    for(int i = 1; i <= m; ++i){
        if(Q[i].op == 2){
            write(ans[i]);
            putchar('\n');
        }
    }
	return 0;
}
```
