为什么一个题能有两个互不包含的最大数据范围啊。

首先由题意得 $i$ 能转移至 $j$ 当且仅当 $x_i-e_i \le x_j \le x_i+e_i$ 且 $y_i-e_i \le y_j \le y_i$。

发现上面这个东西是很容易用 cdq 分治优化转移的，但是 $y$ 相同的点之间的转移，特别是不能互相转移的东西，不太好搞。

再看一眼数据范围。~~什么拼好题。~~

### Subtask 1, 2, 6

在这些情况中 $e$ 相同。于是我们把 $y$ 相同且能互相转移的点融合成一个点，设这些点中 $x$ 最小为 $x_{i, 1}$，最大为 $x_{i, 2}$。容易发现对于坐标 $x \in [x_{i, 1}-e, x_{i, 2}+e]$，都必定存在一个融合前的点满足 $|x-x_i| \le e$，否则这个点不应该被融合。

于是剩下的 $y$ 相同的点之间都不可能转移了，我们用 cdq 搞这个即可。

### Subtask 3, 4, 5, 7, 8

在这些情况中 $y$ 不同。

我们发现让我们头疼的 $y$ 相同的点之间的转移不存在了，于是我们直接拿 cdq 做就行了。

两个 Subtask 的复杂度都是 $\mathrm O(n \log^2 n)$。

```cpp
#include <bits/stdc++.h>
#define llong long long
#define N 200005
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

int n, h;
struct Node{
	int x, y, s, e; 
	llong val;
} a[N];

namespace Subtask1_2_6{
	struct Node2{
		int x1, x2, y;
		llong val, s;
	} tmp[N];
	
	int e;
	llong ans;
	
	llong val[N<<2], tag1[N<<2], tag2[N<<2];
	#define ls(x) (x<<1)
	#define rs(x) (x<<1|1)
	#define mid ((l+r)>>1)
	
	inline void pushup(int x){
		val[x] = max(val[ls(x)], val[rs(x)]);
		return;
	}
	inline void addtag1(int x){
		val[x] = tag2[x] = 0;
		tag1[x] = true;
		return;
	}
	inline void addtag2(int x, llong k){
		val[x] = max(val[x], k);
		tag2[x] = max(tag2[x], k);
		return;
	}
	inline void pushdown(int x){
		if(tag1[x]){
			addtag1(ls(x));
			addtag1(rs(x));
			tag1[x] = false;
		}
		if(tag2[x]){
			addtag2(ls(x), tag2[x]);
			addtag2(rs(x), tag2[x]);
			tag2[x] = 0;
		}
		return;
	}
	inline void modify(int L, int R, llong k, int x = 1, int l = -5e4, int r = 5e4){
		if(L <= l && R >= r) return addtag2(x, k);
		pushdown(x);
		if(L <= mid) modify(L, R, k, ls(x), l, mid  );
		if(R >  mid) modify(L, R, k, rs(x), mid+1, r);
		pushup(x);
		return;
	}
	inline void clear(int L, int R, int x = 1, int l = -5e4, int r = 5e4){
		if(L <= l && R >= r) return addtag1(x);
		pushdown(x);
		if(L <= mid) clear(L, R, ls(x), l, mid  );
		if(R >  mid) clear(L, R, rs(x), mid+1, r);
		pushup(x);
		return;
	}
	inline llong query(int L, int R, int x = 1, int l = -5e4, int r = 5e4){
		if(L <= l && R >= r) return val[x];
		pushdown(x);
		llong res = 0;
		if(L <= mid) res = max(res, query(L, R, ls(x), l, mid  ));
		if(R >  mid) res = max(res, query(L, R, rs(x), mid+1, r));
		return res;
	}
	
	inline void cdq(int l, int r){
		if(l == r) return;
		cdq(mid+1, r);
		sort(tmp+mid+1, tmp+r+1, [&](Node2 o1, Node2 o2){return o1.y-e < o2.y-e;});
		int i = l, j = mid+1;
		while(i <= mid){
			while(j <= r && tmp[j].y-e <= tmp[i].y)
				modify(tmp[j].x1-e, tmp[j].x2+e, tmp[j].val), ++j;
			tmp[i].val = max(tmp[i].val, query(tmp[i].x1, tmp[i].x2)+tmp[i].s);
			++i;
		}
		for(int k = mid+1; k < j; ++k)
			clear(tmp[k].x1-e, tmp[k].x2+e);
		cdq(l, mid);
	}
	
	int solve(){
		sort(a+1, a+n+1, [&](Node o1, Node o2){return o1.y==o2.y ? o1.x<o2.x : o1.y<o2.y;});
		int cnt = 0;
		e = a[1].e;
		for(int i = 1, j = 2; i <= n; i = j, ++j){
			llong s = a[i].s;
			while(j <= n && a[j].y == a[i].y && a[j].x <= a[j-1].x+e) s += a[j++].s;
			tmp[++cnt] = {a[i].x, a[j-1].x, a[i].y, s, s};
		}
		n = cnt;
		cdq(1, n);
		for(int i = 1; i <= n; ++i) ans = max(ans, tmp[i].val);
		printf("%lld", ans);
		return 0;
	}
}

namespace Subtask3_4_5_7_8{
	llong val[N<<2], tag1[N<<2], tag2[N<<2];
	#define ls(x) (x<<1)
	#define rs(x) (x<<1|1)
	#define mid ((l+r)>>1)
	
	inline void addtag1(int x){
		val[x] = tag2[x] = 0;
		tag1[x] = true;
		return;
	}
	inline void addtag2(int x, llong k){
		val[x] = max(val[x], k);
		tag2[x] = max(tag2[x], k);
		return;
	}
	inline void pushdown(int x){
		if(tag1[x]){
			addtag1(ls(x));
			addtag1(rs(x));
			tag1[x] = false;
		}
		if(tag2[x]){
			addtag2(ls(x), tag2[x]);
			addtag2(rs(x), tag2[x]);
			tag2[x] = 0;
		}
		return;
	}
	inline void modify(int L, int R, llong k, int x = 1, int l = -5e4, int r = 5e4){
		if(L <= l && R >= r) return addtag2(x, k);
		pushdown(x);
		if(L <= mid) modify(L, R, k, ls(x), l, mid  );
		if(R >  mid) modify(L, R, k, rs(x), mid+1, r);
		return;
	}
	inline void clear(int L, int R, int x = 1, int l = -5e4, int r = 5e4){
		if(L <= l && R >= r) return addtag1(x);
		pushdown(x);
		if(L <= mid) clear(L, R, ls(x), l, mid  );
		if(R >  mid) clear(L, R, rs(x), mid+1, r);
		return;
	}
	inline llong query(int pos, int x = 1, int l = -5e4, int r = 5e4){
		if(l == r) return val[x];
		pushdown(x);
		if(pos <= mid) return query(pos, ls(x), l, mid  );
		else           return query(pos, rs(x), mid+1, r);
	}
	
	inline void cdq(int l, int r){
		if(l == r) return;
		cdq(mid+1, r);
		sort(a+mid+1, a+r+1, [&](Node o1, Node o2){return o1.y-o1.e < o2.y-o2.e;});
		int i = l, j = mid+1;
		while(i <= mid){
			while(j <= r && a[j].y-a[j].e <= a[i].y)
				modify(a[j].x-a[j].e, a[j].x+a[j].e, a[j].val), ++j;
			a[i].val = max(a[i].val, query(a[i].x)+a[i].s);
			++i;
		}
		for(int k = mid+1; k < j; ++k)
			clear(a[k].x-a[k].e, a[k].x+a[k].e);
		cdq(l, mid);
	}
	
	llong ans;
	int solve(){
		for(int i = 1; i <= n; ++i) a[i].val = a[i].s;
		sort(a+1, a+n+1, [&](Node o1, Node o2){return o1.y < o2.y;});
		cdq(1, n);
		for(int i = 1; i <= n; ++i) ans = max(ans, a[i].val);
		printf("%lld", ans);
		return 0;
	}
}

int main(){
	freopen("in.txt", "r", stdin);
	read(n, h);
	for(int i = 1; i <= n; ++i)
		read(a[i].x, a[i].y, a[i].s, a[i].e);
	bool flag = true;
	for(int i = 1; i <= n; ++i)
		if(a[i].e != a[1].e) flag = false;
	if(flag) return Subtask1_2_6::solve();
	else     return Subtask3_4_5_7_8::solve();
}

```
