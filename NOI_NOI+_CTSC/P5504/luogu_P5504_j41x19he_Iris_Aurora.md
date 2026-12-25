我们令 $dp_i$ 表示前 $i$ 个贝壳可以变出柠檬数量的最大值。

然后我们可以列出转移方程：

$$dp_i=\max\{dp_{j-1}+val(i,j)\}$$。

$val(i,j)$ 表示 $[i,j]$ 段变出柠檬数量的最大值。

然后我们发现 $dp_i$ 是单调不减的，那么一个转移是有意义的当且仅当 $a_i=a_j$，于是进一步简化转移方程：

$$dp_i=\max_{\begin{subarray}{l}
   a_i=a_j=k\\
   1\le j\le i
\end{subarray}}\{dp_{j-1}+k\times [s_{i,k}-(s_{j,k}-1)]^2\}$$。

然后我们开始推式子：

$$
dp_i=dp_{j-1}+k\times (s_{i,k})^2+k\times (s_{j,k}-1)^2-2\times k\times s_{i,k}\times (s_{j,k}-1)\\
dp_i-k\times (s_{i,k})^2=-2\times k\times (s_{j,k}-1) \times s_{i,k}+(dp_{j-1}+k\times (s_{j,k}-1)^2)
$$

然后这个式子就变成了一个经典斜率优化形式 $b_i=y_j-k_ix_j$：

$$
\begin{cases}
   b_i = dp_i-k\times (s_{i,k})^2\\
   y_j = dp_{j-1}+k\times (s_{j,k}-1)^2\\
   k_i =  2s_{i,k}\\
   x_j = k\times (s_{j,k}-1)\\
\end{cases}
$$
~~完结撒花。~~

----
呃呃偏题了，因为今天学了李超线段树，所以我们尝试用李超线段树维护。

这个式子的右边可以变成 $k_jx_i+b_j$ 的形式：

$$
\begin{cases}
   b_j = dp_{j-1}+k\times (s_{j,k}-1)^2\\
   k_j = -2\times k\times (s_{j,k}-1)\\
   x_i = s_{i,k}\\
\end{cases}
$$

然后就可以维护了，即求 $dp_i=\max\{k_jx_i+b_j\}+k\times (s_{i,k})^2$。

附上代码：

```cpp
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const int MAXN = 1e5 + 10;
const int MAXM = 1e4 + 10;
const ll inf = 0x3f3f3f3f3f3f3f3f;
int n;
int a[MAXN],cnt[MAXM];
int rt[MAXM];
ll f[MAXN];
struct Line{
	ll k,b;
	ll Get(int x){
		return (ll)(k*x+b); 
	}
}e[MAXN];
struct Lichao_Segment_Tree{
	#define ls t[x].Ls
	#define rs t[x].Rs
	int tot=0;
	struct node{
		int l,r;
		int id;
		int Ls,Rs;
	}t[MAXN<<4];
	void build(int &x,int l,int r){
		x=++tot;
		t[x].l=l,t[x].r=r,t[x].id=t[x].Ls=t[x].Rs=0;
		if(l==r) return ;
		int mid=(l+r)>>1;
		build(ls,l,mid);
		build(rs,mid+1,r);
	}
	void update(int x,int k){
		if(!t[x].id){
			t[x].id=k;
			return ;
		}
		int mid=(t[x].l+t[x].r)>>1;
		if(e[k].Get(mid)>e[t[x].id].Get(mid)) swap(t[x].id,k);
		if(e[k].Get(t[x].l)>e[t[x].id].Get(t[x].l)) update(ls,k);
		if(e[k].Get(t[x].r)>e[t[x].id].Get(t[x].r)) update(rs,k);
	}
	ll query(int x,int p){
		if(!t[x].id) return 0;
		ll res=e[t[x].id].Get(p);
		if(t[x].l==t[x].r) return res;
		int mid=(t[x].l+t[x].r)>>1;
		if(p<=mid) res=max(res,query(ls,p));
		else res=max(res,query(rs,p));
		return res;
	}
}T;
int main(){
	scanf("%d",&n);
	FL(i,1,n) scanf("%d",&a[i]),cnt[a[i]]++;
	FL(i,1,10000)
		if(cnt[i]) T.build(rt[i],1,cnt[i]);
	memset(cnt,0,sizeof(cnt));
	FL(i,1,n){
		cnt[a[i]]++;
		e[i].k=-2ll*a[i]*(cnt[a[i]]-1);
		e[i].b=f[i-1]+1ll*a[i]*(cnt[a[i]]-1)*(cnt[a[i]]-1);
		T.update(rt[a[i]],i);
		f[i]=T.query(rt[a[i]],cnt[a[i]])+1ll*a[i]*cnt[a[i]]*cnt[a[i]];
	}
	printf("%lld\n",f[n]);
}
```
