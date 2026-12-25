数据结构题被区间 dp 艹 过去了，这是怎么一回事呢？

下文中 $V$ 表示值域。

我们考虑枚举右端点 $j\in [l,r]$，找到对应的 $i\in [l,j]$ 使 $[i,j]$ 的异或和最大。利用可持久化 trie 可以 $O(\log n)$ 处理单次询问，暴力时间复杂度 $O(n^2\log V)$。

注意到没有修改操作，显然可以预处理；考虑分块（数据范围不大所以直接取块长为 $\sqrt{n}\approx 200$），设 $g_{i,j}$ 表示块 $i\sim j$ 内最大子区间异或和，建出一颗正的可持久化 trie 可以做到 $O(n\sqrt n\log V)$ 预处理。

对于询问，假设左右两个散块为 $p,q$，对答案 $[l,r]$ 分类讨论：

1. $[l,r]$ 在 $p+1\sim q-1$ 块中：直接调用 $g_{p+1,q-1}$。

2. $r$ 在块 $q$ 中：枚举 $q$ 中的每个元素作为右端点，用可持久化 trie 求出对应右端点的最大左端点。时间复杂度 $O(\sqrt n\log V)$。

3. $l$ 在块 $p$ 中：枚举 $p$ 中的每个元素作为左端点，倒着建一个可持久化 trie 求答案。时间复杂度 $O(\sqrt n\log V)$。

因为 $\max$ 具有区间可重复贡献的性质，所以 $l$ 在块 $p$，$r$ 在块 $q$ 的情况重复计算对答案没有影响。

总时间复杂度为 $O((n+q)\sqrt n\log V)$。

~~（代码写的太丑请尽量不要参考）~~。


```cpp
#include <iostream>
#include <cstdio>
using namespace std;
const int N=12005,V=35,B=200,M=200;
typedef long long ll;
struct DS{
	int tr[N*40][2],mx[N*40],tot,o,rt[N],n;
	ll s[N];
	void init(ll a[],int op,int nn){
		o=op,n=nn;
		if(!o){
			for(int i=1;i<=n;i++)s[i]=s[i-1]^a[i];
		}else{
			for(int i=1;i<=n;i++)s[i]=s[i-1]^a[n-i+1];
		}
		rt[0]=++tot,insert(rt[0],0,0,0ll,V);
		for(int i=1;i<=n;i++){
			rt[i]=++tot;
			insert(rt[i],rt[i-1],i,s[i],V);
		}
	}
	ll ask(int x,int l,int r){
		if(o)x=n-x+1,l=n-l+1,r=n-r+1,swap(l,r);
		return Ask(rt[r-1],l-1,V,s[x],0);
	}
	void insert(int p,int q,int id,ll val,int k){
		if(k<0){
			mx[p]=id;return;
		}else{
			int c=((val>>k)&1);
			tr[p][c^1]=tr[q][c^1];
			tr[p][c]=++tot;
			insert(tr[p][c],tr[q][c],id,val,k-1);
			mx[p]=max(mx[tr[p][c]],mx[tr[q][c]]);
		}
	}
	ll Ask(int p,int lim,int k,ll val,ll ans){
		if(k<0)return ans;
		int c=((val>>k)&1);
		if(!tr[p][c^1]||mx[tr[p][c^1]]<lim)return Ask(tr[p][c],lim,k-1,val,ans);
		else return Ask(tr[p][c^1],lim,k-1,val,ans^(1<<k));
	}
}tr1,tr2;
int n,m,L[M],R[M],pos[N],t;
ll a[N],g[M][M];
int main(){
	scanf("%d %d",&n,&m);
	for(int i=1;i<=n;i++)scanf("%lld",a+i);
	tr1.init(a,0,n);
	tr2.init(a,1,n);
	t=n/B;
	for(int i=1;i<=t;i++)L[i]=R[i-1]+1,R[i]=i*B;
	if(R[t]<n){t++;L[t]=R[t-1]+1;R[t]=n;}
	for(int i=1;i<=t;i++)for(int j=L[i];j<=R[i];j++)pos[j]=i;
	for(int i=1;i<=t;i++){
		for(int j=i;j<=t;j++){
			if(j>i)g[i][j]=g[i][j-1];
			for(int k=L[j];k<=R[j];k++)g[i][j]=max(g[i][j],tr1.ask(k,L[i],k));
		}
	}
	ll lst=0,l,r;
	while(m--){
		scanf("%d %d",&l,&r);
		l=(l+lst)%n+1,r=(r+lst)%n+1;
		if(l>r)swap(l,r);
		lst=0;
		if(pos[l]==pos[r]){
			for(int i=l;i<=r;i++)lst=max(lst,tr1.ask(i,l,i));
		}else{
			int p=pos[l],q=pos[r];
			lst=g[p+1][q-1];
			for(int i=L[q];i<=r;i++)lst=max(lst,tr1.ask(i,l,i));
			for(int i=l;i<=R[p];i++)lst=max(lst,tr2.ask(i,i,r));
		}
		printf("%lld\n",lst);
	}
	return 0;
}
```

其实 $n,q$ 开到 $5\times 10^4$ 就可以把 dp 冲掉了。

如有错误，请指出。
