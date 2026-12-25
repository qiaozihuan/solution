以下集合指可重集。设集合 $S$，一次操作 $x$ 会让 $x$ 替换掉 $S\cap\{x\}$ 中最小值。如果有多次操作，设 $O=\{x\}$，$S'$ 即为 $S\cup O$ 的前 $|S|$ 大值。

将求区间和变为求前缀和。设当前操作过的 $x$ 集合 $O$。现在即求 $\{a_1,\cdots,a_i\}\cap O$ 的前 $i$ 小值。维护 $O$ 的值域线段树，序列前缀值域主席树， 查询时一起跑即可。

```cpp
#include<bits/stdc++.h>
using namespace std;

using ll = long long;

const int N = 5e5 + 5;

int n,m,a[N],rt[N],RT,cnt;
struct { int lc,rc,v; ll s; } T[N * 30];

#define mid ((L + R) / 2)

void upd(int p,bool f,int &i,int L = 1,int R = n){
	if(f) T[++cnt] = T[i],i = cnt; else if(!i) i = ++cnt;
	++T[i].v,T[i].s += p;
	if(L == R) return;
	p <= mid ? upd(p,f,T[i].lc,L,mid) : upd(p,f,T[i].rc,mid + 1,R);
}

ll qry(int k,int i,int j,int L = 1,int R = n){
	if(L == R) return 1ll * min(k,T[i].v + T[j].v) * L;
	if(k <= T[T[i].rc].v + T[T[j].rc].v) return qry(k,T[i].rc,T[j].rc,mid + 1,R);
	return T[T[i].rc].s + T[T[j].rc].s + qry(k - T[T[i].rc].v - T[T[j].rc].v,T[i].lc,T[j].lc,L,mid);
}

int main(){
	scanf("%d%d",&n,&m);
	for(int i = 1;i <= n;++i) scanf("%d",a + i),rt[i] = rt[i - 1],upd(a[i],1,rt[i]);
	for(int x,l,r;m--;){
		scanf("%d%d%d",&x,&l,&r),upd(x,0,RT);
		printf("%lld\n",qry(r,rt[r],RT) - qry(l - 1,rt[l - 1],RT));
	}
	return 0;
}
```
