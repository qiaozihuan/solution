容易看出方程式 $dp_i = dp_j + (n-j) \max_{k-j+1}^{i} a_k$。这个式子是很容易想到斜率优化的。但是合并凸壳不太好做。

观察 Subtask 4，我们发现这个 Subtask 的答案显然等于 $na_1$。仔细思考后我们发现对于一个连续的不增子序列，设子序列开头为 $i$，中间任一元素为 $j$，如果你把 $j$ 选为一段的开头那么在付出 $a_i(n-i)$ 的代价之外你还需要付出额外的 $a_j(n-j)$ 的代价，但是如果 $i$ 的段包含了 $j$ 那么只需要付出 $a_i(n-i)$ 的代价。故对于一个连续的不增子序列，只选开头最优。

于是我们把这个序列变成了不降的，发现方程式变为了 $dp_i = dp_j + (n-j)a_i$，斜率优化搞搞即可。

```cpp
#include <bits/stdc++.h>
#define llong long long
#define N 1000006
using namespace std;

#define bs (1<<20)
char buf[bs], *p1, *p2;
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,bs,stdin),p1==p2)?EOF:*p1++)
template<typename T>
inline void read(T& x){
	x = 0; int w = 1;
	char ch = gc();
	while(ch < '0' || ch > '9'){
		if(ch == '-') w = -w;
		ch = gc();
	}
	while(ch >= '0' && ch <= '9')
		x = (x<<3)+(x<<1)+(ch^48), ch = gc();
	x *= w;
}
template<typename T, typename ...Args>
inline void read(T& x, Args& ...y){
	return read(x), read(y...);
}

int n;
llong a[N], dp[N];

struct Seg{
	llong k, b;
};
#define gety(s,x) (s.k*x+s.b)

Seg val[N<<6]; int ls[N<<6], rs[N<<6], tsiz, root;
#define mid ((l+r)>>1)

inline int newnode(){
	return ++tsiz;
}
inline void modify(Seg k, int& x = root, int l = 1, int r = 1e9){
	if(!x) return val[x = newnode()] = k, void();
	Seg k1 = val[x], k2 = k;
	if(gety(k1, mid) > gety(k2, mid)) swap(k1, k2);
	val[x] = k1;
	if(l == r) return;
	if(gety(k1, l) > gety(k2, l)) modify(k2, ls[x], l, mid  );
	if(gety(k1, r) > gety(k2, r)) modify(k2, rs[x], mid+1, r);
	return;
}
inline llong query(int pos, int& x = root, int l = 1, int r = 1e9){
	if(!x) return 1e18+3;
	llong res = gety(val[x], pos);
	if(pos <= mid) res = min(res, query(pos, ls[x], l, mid  ));
	else           res = min(res, query(pos, rs[x], mid+1, r));
	return res;
}

int main(){
//	freopen("in.txt", "r", stdin);
	read(n);
	for(int i = 1; i <= n; ++i) read(a[i]);
	for(int i = 1; i <= n; ++i) a[i] = max(a[i], a[i-1]);
	modify({n, 0});
	for(int i = 1; i <= n; ++i){
		dp[i] = query(a[i]);
		modify({n-i, dp[i]});
	}
	printf("%lld", dp[n]);
	return 0;
}
