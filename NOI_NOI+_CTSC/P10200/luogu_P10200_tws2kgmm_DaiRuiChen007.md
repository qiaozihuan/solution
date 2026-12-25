[Problem Link](https://www.luogu.com.cn/problem/P10200)

**题目大意**

> 给定 $a_1\sim a_n$，将所有数划分成 $X,Y$ 两个子集，使得 $X$ 中任意两个不同元素异或和 $\ge k_1$，$Y$ 中任意两个不同元素异或和 $\ge k_2$，求方案数。
>
> 数据范围：$n\le 2\times 10^5,a_i,k_1,k_2<2^{60}$。

**思路分析**

根据经典结论，如果有 $x<y<z$，那么一定有 $x\oplus z>\min(x\oplus y,y\oplus z)$，可以分讨 $\mathrm{highbit}$ 分布情况证明。

因此我们把 $a_i$ 从小到大排序，只要 $X,Y$ 的邻项异或和 $\ge k_1,k_2$ 即可。

设 $f_{i,j}$ 表示 dp 到 $a_i$ 且 $a_i\in X$，上一个在 $Y$ 中的元素是 $a_j$，$g_{i,j}$ 类似定义。

考虑 $f_{i,j}$ 的转移，如果 $a_i\oplus a_{i+1}\ge k_1$，那么 $f_{i+1,j}=f_{i,j}$，否则 $f_{i+1,j}=0$。

如果 $a_j\oplus a_{i+1}\ge k_2$，$f_{i,j}$ 可以转移到 $g_{i+1,i}$，特殊处理 $j=0$ 的情况。

因此我们只要维护数据结构支持整体清空，查询 $\sum\limits_{i\oplus x\ge k}f_i$ 的值，直接用 Trie 树维护懒标记和子树和即可。

时间复杂度 $\mathcal O(n\log V)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=2e5+5,MOD=1e9+7;
void add(int &x,int y) { x=(x+y>=MOD)?x+y-MOD:x+y; }
namespace T {
struct Node {
	int s[2],f[2]; bool tg[2];
	Node() { s[0]=s[1]=f[0]=f[1]=tg[0]=tg[1]=0; }
}	tr[MAXN*64];
void adt(Node &p,int o) { p.tg[o]=true,p.f[o]=0; }
void psd(Node &p) {
	for(int o:{0,1}) if(p.tg[o]) {
		if(p.s[0]) adt(tr[p.s[0]],o);
		if(p.s[1]) adt(tr[p.s[1]],o);
		p.tg[o]=false;
	}
}
int tot=1;
void ins(ll z) {
	int p=1;
	for(int i=59;~i;--i) {
		int c=z>>i&1;
		if(!tr[p].s[c]) tr[p].s[c]=++tot;
		p=tr[p].s[c];
	}
}
void upd(ll z,int x,int o) {
	int p=1;
	for(int i=59;~i;--i) {
		psd(tr[p]),add(tr[p].f[o],x);
		p=tr[p].s[z>>i&1];
	}
	add(tr[p].f[o],x);
}
int qry(ll z,ll k,int o) {
	int p=1,x=0;
	for(int i=59;~i;--i) {
		psd(tr[p]);
		int q=tr[p].s[(z>>i&1)^1];
		if(k>>i&1) p=q;
		else add(x,tr[q].f[o]),p=tr[p].s[z>>i&1];
	}
	return x;
}
}
int n;
ll a[MAXN],X,Y;
signed main() {
	scanf("%d%lld%lld",&n,&X,&Y),--X,--Y;
	for(int i=1;i<=n;++i) scanf("%lld",&a[i]),T::ins(a[i]);
	sort(a+1,a+n+1);
	ll cur=1ll<<60;
	for(int i=2;i<=n;++i) {
		int f=(T::qry(a[i],X,0)+(cur>Y))%MOD;
		int g=(T::qry(a[i],Y,1)+(cur>X))%MOD;
		if((a[i-1]^a[i])<=X) T::adt(T::tr[1],1);
		if((a[i-1]^a[i])<=Y) T::adt(T::tr[1],0);
		if(f) T::upd(a[i-1],f,1);
		if(g) T::upd(a[i-1],g,0);
		if(i>1) cur=min(cur,a[i-1]^a[i]);
	}
	int ans=(T::tr[1].f[0]+T::tr[1].f[1])%MOD;
	printf("%d\n",ans);
	return 0;
}
```
