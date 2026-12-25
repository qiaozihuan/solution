$v=10^5$ 级别的取模。考虑根号分治。

$k\le\sqrt v$：分别处理每个 $k$，问题变成取模后数列的 RMQ。线段树。复杂度 $O(n\sqrt v+m\log n)$。

$k\gt\sqrt v$：莫队时维护每个数是否出现的 `bitset`，`_Find_next()` 找每个循环节的最小答案。复杂度 $O\left(n\sqrt m+m\sqrt v\times\dfrac nw\right)$。

然后过不了。

快读。有些没意义的函数拆掉。手写数组代替 `vector`。没有询问时的特判。莫队块长 $\dfrac n{\sqrt m}$。

然后每个点都能过。只是因为分治界原因不能同时过。

于是我们写个函数，对于一个分治界，尝试估价算法的总计算量。于是可以对数据找到最合适的分治边界。

乱调估价。过了。但是我说的很抽象。看代码吧。

```cpp
#include<bits/stdc++.h>
using namespace std;

// IO

const int N = 3e5 + 5,M = 1e5 + 5;

int n,m,a[N],c[N],ans[N];
bitset<M> b;
int L[N],R[N],K[N];
struct Qry{ int l,r,k,i,b; } Q[N];
int sz[N],cur[N];

namespace sgt{
	int T[N << 2];
	
	#define lc (i << 1)
	#define rc (lc | 1)
	#define mid ((L + R) >> 1)
	#define ls lc,L,mid
	#define rs rc,mid + 1,R
	#define _ int i = 1,int L = 1,int R = n
	
	void build(int k,_){
		if(L == R) return void(T[i] = a[L] % k);
		build(k,ls); build(k,rs); T[i] = min(T[lc],T[rc]);
	}
	
	int qry(int l,int r,_,int s = 2e9){
		if(l <= L && R <= r) return T[i];
		if(l <= mid) s = qry(l,r,ls);
		if(r > mid) s = min(s,qry(l,r,rs));
		return s;
	}
}

int calc(int Bl){
	int tot = 0,cnt = 0;
	static bool vis[N];
	int x = *max_element(a + 1,a + n + 1);
	for(int i = 1;i <= m;++i){
		if(K[i] < Bl){
			if(!vis[i]) vis[i] = 1,tot += n * 4;
			tot += __lg(n) * 3;
		} else ++cnt,tot += x / K[i] * 5;
	}
	tot += n * sqrt(cnt + 1) * 5;
	return tot;
}

int main(){
	n = read(),m = read();
	for(int i = 1;i <= n;++i) a[i] = read();
	for(int i = 1;i <= m;++i)
		L[i] = read(),R[i] = read(),K[i] = read();
	int S = 256,cS = calc(S);
	for(int i = 200,cT;i <= 480;i += 18)
		if((cT = calc(i)) < cS) cS = cT,S = i;
	for(int i = 1;i <= m;++i) ++sz[min(K[i],S)];
	for(int i = 1;i <= S;++i) sz[i] += (cur[i] = sz[i - 1]);
	for(int i = 1;i <= m;++i) Q[cur[min(K[i],S)]++] = {L[i],R[i],K[i],i,0};
	for(int i = 2;i < S;++i) if(sz[i] - sz[i - 1]){
		sgt::build(i);
		for(int j = sz[i - 1];j < sz[i];++j)
			ans[Q[j].i] = sgt::qry(Q[j].l,Q[j].r);
	}
	if(sz[S] - sz[S - 1]){
		int bl = n / sqrt(sz[S] - sz[S - 1] + 1) + 1;
		for(int i = sz[S - 1];i < sz[S];++i) Q[i].b = Q[i].l / bl;
		sort(Q + sz[S - 1],Q + sz[S],[](Qry a,Qry b){
			return a.b ^ b.b ? a.l < b.l : a.b & 1 ? a.r < b.r : a.r > b.r;
		});
		for(int i = sz[S - 1],l = 1,r = 0;i < sz[S];++i){
			while(r < Q[i].r) !c[a[++r]]++ && (b[a[r]] = 1);
			while(l > Q[i].l) !c[a[--l]]++ && (b[a[l]] = 1);
			while(r > Q[i].r) !--c[a[r]] && (b[a[r]] = 0),--r;
			while(l < Q[i].l) !--c[a[l]] && (b[a[l]] = 0),++l;
			ans[Q[i].i] = 2e9;
			for(int j = b._Find_first();ans[Q[i].i] && j < b.size();j = b._Find_next((j / Q[i].k + 1) * Q[i].k - 1))
				if(j < b.size()) ans[Q[i].i] = min(ans[Q[i].i],j % Q[i].k);
		}
	}
	for(int i = 1;i <= m;++i) print(ans[i]),putchar('\n');
	return fwrite(obuf,C-obuf,1,stdout),0;
}
```
