### 思路：

首先注意到答案的值域在 $[1, n]$  之间。

考虑莫队，故需要支持 $N \sqrt{N}$ 次单点修改，$Q$ 次全局最大值的查询；直接使用堆或平衡树维护可以做到 $O(N \sqrt{N \log N})$，应该过不去。

因为是全局查询，故考虑套上一个值域分块，维护每个值域块内是否有数即可做到单点修改 $O(1)$，全局查询 $O(\sqrt{N})$。

总时间复杂度为 $O(N \sqrt{N})$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define mkp(x, y) make_pair(x, y)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
typedef unsigned int uint;
bool Begin;
const int N = 2e5 + 10;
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
int n, q, t, k;
int a[N], id[N], ans[N], cnt[N], num[N], L[N], R[N];
struct Ques{
	int l, r, x;
	inline bool operator<(const Ques&rhs)const{
		if(id[l] ^ id[rhs.l])
		  return id[l] < id[rhs.l];
		return r < rhs.r;
	}
}Q[N];
namespace Block{
	int a[N], h[N];
	inline void add(int x, int v){
		if(!x)
		  return ;
		//cerr << x << ' ' << v << '\n';
		a[x] += v;
		h[id[x]] += v;
	}
	inline int ask(){
		for(int i = k; i >= 1; --i)
		  if(h[i])
			for(int j = R[i]; j >= L[i]; --j)
			  if(a[j])
			    return j;
		return 0;
	}
}
inline void add(int x, int v){
	//cerr << x << ' ';
	x = a[x];
	//cerr << a[x] << ' ' << cnt[x] << '\n';
	Block::add(cnt[x] * num[cnt[x]], -1);
	--num[cnt[x]];
	Block::add(cnt[x] * num[cnt[x]], 1);
	cnt[x] += v;
	Block::add(cnt[x] * num[cnt[x]], -1);
	++num[cnt[x]];
	Block::add(cnt[x] * num[cnt[x]], 1);
}
bool End;
int main(){
	num[0] = 1e9;
	n = read(), q = read();
	for(int i = 1; i <= n; ++i)
	  a[i] = read();
	for(int i = 1; i <= q; ++i)
	  Q[i] = {(int)read(), (int)read(), i};
	t = sqrt(n), k = (n + t - 1) / t;
	for(int i = 1; i <= n; ++i)
	  id[i] = (i - 1) / t + 1;
	for(int i = 1; i <= k; ++i){
		L[i] = R[i - 1] + 1;
		R[i] = i * t;
	}
	R[k] = n;
	sort(Q + 1, Q + q + 1);
	int l = 1, r = 0;
	for(int i = 1; i <= q; ++i){
		while(l > Q[i].l)
		  add(--l, 1);
		while(r < Q[i].r)
		  add(++r, 1);
		while(l < Q[i].l)
		  add(l++, -1);
		while(r > Q[i].r)
		  add(r--, -1);
		ans[Q[i].x] = Block::ask();
	}
	for(int i = 1; i <= q; ++i){
		write(ans[i]);
		putchar('\n');
	}
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
