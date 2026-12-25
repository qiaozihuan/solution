考虑从前往后推，考虑 $p_i,p_{2i},p_{2i+1}$，我们发现在这里进行完交换之后左右子树就独立了；而我们的首要目标是最小化 $p_i$。设这三个数是 $a,b,c$，讨论一下两边是否交换，发现交换完之后有四种情况：

```
    a    |    b    |    c    |    c
  b   c  |  a   c  |  b   a  |  a   b
```

可以发现，如果 $a,b$ 之一是最小值，那么交换方案唯一；否则我们需要把 $c$ 换上来，然后决策把 $a,b$ 中的哪个分配到左边，哪个分配到右边。

不难发现这只需要知道 $a,b$ 如果放在左边或右边，它们最终会被排到什么位置；然后我们尽量把小的那个排的靠前即可。可以设 $f(u,j)$ 表示如果在 $u$ 的子树内，先令 $p_u=j$，最终这个 $j$ 会被放到什么位置，但时间复杂度至少为 $O(n^2)$。

注意到所有点的子树大小之和为 $O(n\log n)$，而如果 $u$ 的子树内有 $x$ 个点，所有的 $f(u,\cdot)$ 至多只会有本质不同的 $x+1$ 种。因此直接记录就行了，复杂度不超过 $O(n\log^2n)$。

```cpp
#include<bits/stdc++.h>

#define ll long long

using namespace std;

inline int read(){
	int x=0,f=1;char c=getchar();
	for(;(c<'0'||c>'9');c=getchar()){if(c=='-')f=-1;}
	for(;(c>='0'&&c<='9');c=getchar())x=x*10+(c&15);
	return x*f;
}

const int N=2e5+5;
vector<int>vals[N],f[N];
int n,a[N];

#define ls(u) (u<<1)
#define rs(u) (u<<1|1)

int getpos(int u,int j){
	int p=lower_bound(vals[u].begin(),vals[u].end(),j)-vals[u].begin();
	if(f[u][p]!=-1)return f[u][p];
	int ans=u;
	if(rs(u)<=n){
		int x=j,y=a[ls(u)],z=a[rs(u)];
		if(x<y&&x<z)ans=u;
		else if(y<x&&y<z)ans=getpos(ls(u),x);
		else{
			if(x<y){
				int Lp=getpos(ls(u),x),Rp=getpos(rs(u),x);
				ans=min(Lp,Rp);
			}
			else{
				int Lp=getpos(ls(u),y),Rp=getpos(rs(u),y);
				if(Lp<Rp)ans=getpos(rs(u),x);
				else ans=getpos(ls(u),x);
			}
		}
	}
	else if(ls(u)<=n){
		if(j<a[ls(u)])ans=u;
		else ans=ls(u);
	}
	else ans=u;
	return f[u][p]=ans;
}

void solve(int u){
	if(rs(u)<=n){
		int x=a[u],y=a[ls(u)],z=a[rs(u)];
		if(x<y&&x<z)solve(ls(u)),solve(rs(u));
		else if(y<x&&y<z)swap(a[u],a[ls(u)]),solve(ls(u)),solve(rs(u));
		else{
			a[u]=z;if(x>y)swap(x,y);
			int Lp=getpos(ls(u),x),Rp=getpos(rs(u),x);
			if(Lp<Rp)a[ls(u)]=x,a[rs(u)]=y,solve(ls(u)),solve(rs(u));
			else a[ls(u)]=y,a[rs(u)]=x,solve(ls(u)),solve(rs(u));
		}
	}
	else if(ls(u)<=n){
		if(a[u]>a[ls(u)])swap(a[u],a[ls(u)]);
	}
}

signed main(void){

#ifdef YUNQIAN
	freopen("in.in","r",stdin);
#endif

	n=read();
	for(int i=1;i<=n;i++)a[i]=read();

	for(int i=1;i<=n;i++){
		int x=i;
		while(x)vals[x].emplace_back(a[i]),x>>=1;
	}
	for(int i=1;i<=n;i++)sort(vals[i].begin(),vals[i].end()),f[i].resize(vals[i].size()+1,-1);
	
	solve(1);
	for(int i=1;i<=n;i++)cout<<a[i]<<" \n"[i==n];

	return 0;
}
```
