偶然看到一年前某个提交的做法，发扬光大一下。

### 题目大意

给你一个长度为 $n$ 序列 $a$，$m$ 次操作，修改操作是将 $[l,r]$ 中值域为 $[u,v]$ 的值修改为 $w$，查询每次给定 $l,r,t,k$，求 $\sum_{i=l}^{r}a^t$，对 $k$ 取模。

除 $n,m$ 和特殊性质外数据随机。

$1\leq n,m,V \leq 10^5,1\leq t,k\leq 10^9$，其中 $V$ 是值域。

### 题目分析

数据随机考虑乱搞，我们用线段树维护当前区间内的最小值和最大值。

每次修改若当前区间内存在节点在修改范围内，则暴力向下递归。

查询若当前区间全为一个值则统计答案，否则向下递归。

数据随机的情况下某个区间很容易被完全覆盖，或者拆分成若干个值域相同的区间，所以直接维护就能过，毕竟时限很大，较优的乱搞不好卡。

### Code

直接这么用线段树维护，每次查询直接用快速幂可能会超时，瞄了眼提交记录，有个老哥是把快速幂优化了一下，不难发现在同一个修改，因为一个区间在线段树上会拆成若干个区间，但是其算的值一样，所以可以记下来当前修改有哪些已经算过了，记忆化一下。

```cpp
#include <iostream>
#include <algorithm>
#include <cstdio>
#include <cstring>
#include <cmath>
#include <queue>
#define int long long
using namespace std;
int read(){
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
const int N = 1e5+5;
int a[N];
int sum[N],id[N],lst;
int ksm(int x,int y,int p){
	if(id[x]==lst){
		return sum[x];
	}
	id[x] = lst;
	int res = 1;
	int xx = x;
	while(y){
		if(y&1){
			res = res*x%p;
		}
		y>>=1;
		x = x*x%p;
	}
	return sum[xx] = res;
}
struct seg{
	struct aa{
		int lc,rc,mx,mi,tag;
	}node[N*2];
	void pushup(int u){
		node[u].mi = min(node[node[u].lc].mi,node[node[u].rc].mi);
		node[u].mx = max(node[node[u].lc].mx,node[node[u].rc].mx);
	}
	void lazy_tag(int u,int x){
		node[u].mx = node[u].mi = x;
		node[u].tag = x;
	}
	void pushdown(int u){
		if(!node[u].tag){
			return;
		}
		lazy_tag(node[u].lc,node[u].tag);
		lazy_tag(node[u].rc,node[u].tag);
		node[u].tag = 0;
	}
	int tot;
	void build(int &u,int l,int r){
		u = ++tot;
		if(l==r){
			node[u].mi = node[u].mx = a[l];
			return;
		} 
		int mid = (l+r)/2;
		build(node[u].lc,l,mid);
		build(node[u].rc,mid+1,r);
		pushup(u);
	} 
	
	void upd(int u,int l,int r,int ll,int rr,int x,int y,int z){
		if(node[u].mx<x||node[u].mi>y){
			return;
		}
		int mid = (l+r)/2;
		pushdown(u);
		if(l==ll&&r==rr){
			if(node[u].mi>=x&&node[u].mx<=y){
				lazy_tag(u,z);
				return;
			}
		}
		if(rr<=mid){
			upd(node[u].lc,l,mid,ll,rr,x,y,z);
		}else if(ll>mid){
			upd(node[u].rc,mid+1,r,ll,rr,x,y,z);
		}else{
			upd(node[u].lc,l,mid,ll,mid,x,y,z);
			upd(node[u].rc,mid+1,r,mid+1,rr,x,y,z);
		}
		pushup(u);
	}
	int ask(int u,int l,int r,int ll,int rr,int t,int k){
		int mid = (l+r)/2;
		if(node[u].mx==node[u].mi){
//			cout<<"U:"<<u<<" "<<node[u].mx<<" "<<l<<" "<<r<<" "<<ll<<" "<<rr<<"\n";
			return (rr-ll+1)%k*ksm(node[u].mx,t,k)%k;
		}
		pushdown(u);
		if(l==ll&&r==rr){
			return (ask(node[u].lc,l,mid,ll,mid,t,k)+ask(node[u].rc,mid+1,r,mid+1,rr,t,k))%k;
		}
		if(rr<=mid){
			return ask(node[u].lc,l,mid,ll,rr,t,k);
		}else if(ll>mid){
			return ask(node[u].rc,mid+1,r,ll,rr,t,k);
		}else{
			return (ask(node[u].lc,l,mid,ll,mid,t,k)+ask(node[u].rc,mid+1,r,mid+1,rr,t,k))%k;
		}
	}
}T; 
int n,m,rt;
void Upd(int l,int r,int u,int v,int w){
	for(int i=l;i<=r;i++){
		if(a[i]>=u&&a[i]<=v){
			a[i] = w;
		}
	}
}
void print(int l,int r,int u,int v){
	cout<<"--------------------\n";
	int res = 0;
	for(int i=l;i<=r;i++){
		cout<<a[i]<<" ";
		res = (res+ksm(a[i],u,v))%v;
	}
	cout<<"\n"<<res<<"\n";
	cout<<"--------------------\n";
}
signed main(){
//	freopen("data.txt","r",stdin);
//	freopen("me.txt","w",stdout);
	n = read();m = read();
	for(int i=1;i<=n;i++){
		a[i] = read();
	}
	T.node[0].mx = -1e18;
	T.node[0].mi =  1e18;
	T.build(rt,1,n);
	int ans = 0;
	for(int i=1;i<=m;i++){
		int op,l,r,u,v,w;
		op = read();l = read();r = read();
		u = read();v = read();
		if(op==0){
			w = read();
			T.upd(rt,1,n,l,r,u,v,w);
//			Upd(l,r,u,v,w);
		}else{
			lst = i;
			int res = T.ask(rt,1,n,l,r,u,v);
			ans^=res;
//			cout<<res<<"\n";
//			print(l,r,u,v);
		}
	}
	cout<<ans<<"\n";
	return 0;
}


```
