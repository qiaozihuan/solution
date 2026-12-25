这种边权看着就比较奇怪，考虑 B 算法：每轮对每个连通块找最小出边，那么每轮连通块个数减半，所以只有 $O(\log n)$ 轮。

把边分成两个方向：

- $x$ 的出边

使用线段树维护区间内权值最小的点和与其不在同一连通块的权值最小的点，那么其中必有至少一个点与 $x$ 不在同一连通块。（单点修改区间查询）

- $y$ 的出边

使用线段树维护对 $y$ 产生贡献的权值最小的 $x$ 和与其不在同一连通块的权值最小的 $x$，那么其中必有至少一个点与 $y$ 不在同一连通块。（区间修改单点查询）

时间复杂度 $O((n+m)\log^2n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace ax_by_c{
typedef long long ll;
typedef pair<int,int> pii;
const int intinf=2e9;
const int N=1e5+5;
struct DSU{
	struct node{
		int fa,sz;
	}a[N];
	void Init(int n){
		for(int i=1;i<=n;i++)a[i]={i,1};
	}
	int find(int x){
		if(a[x].fa==x)return x;
		return a[x].fa=find(a[x].fa);
	}
	bool meg(int x,int y){
		x=find(x),y=find(y);
		if(x==y)return 0;
		if(a[x].sz>a[y].sz)swap(x,y);
		a[x].fa=y;
		a[y].sz+=a[x].sz;
		return 1;
	}
}dsu;
int n,m,cnt,a[N],x[N],l[N],r[N],mw[N],mv[N];
ll ans;
pii meg(pii x,pii y){
	if(!x.first||(y.first&&a[x.first]>a[y.first]))swap(x,y);
	if(y.first&&(!x.second||a[y.first]<a[x.second]))if(dsu.find(x.first)!=dsu.find(y.first))swap(x.second,y.first);
	if(y.second&&(!x.second||a[y.second]<a[x.second]))if(dsu.find(x.first)!=dsu.find(y.second))swap(x.second,y.second);
	return x;
}
struct DS1{
	pii tr[N*4];
	void pu(int u){
		tr[u]=meg(tr[u<<1],tr[u<<1|1]);
	}
	void upd(int u,int l,int r,int p){
		if(l==r){
			tr[u]={l,0};
			return ;
		}
		int mid=l+((r-l)>>1);
		if(p<=mid)upd(u<<1,l,mid,p);
		else upd(u<<1|1,mid+1,r,p);
		pu(u);
	}
	pii Q(int u,int l,int r,int ql,int qr){
		if(ql<=l&&r<=qr)return tr[u];
		int mid=l+((r-l)>>1);
		if(qr<=mid)return Q(u<<1,l,mid,ql,qr);
		if(mid+1<=ql)return Q(u<<1|1,mid+1,r,ql,qr);
		return meg(Q(u<<1,l,mid,ql,qr),Q(u<<1|1,mid+1,r,ql,qr));
	}
}ds1;
struct DS2{
	pii tr[N*4];
	void pd_(int u,pii x){
		tr[u]=meg(tr[u],x);
	}
	void pd(int u){
		pd_(u<<1,tr[u]),pd_(u<<1|1,tr[u]),tr[u]={0,0};
	}
	void clr(int u,int l,int r){
		tr[u]={0,0};
		if(l==r)return ;
		int mid=l+((r-l)>>1);
		clr(u<<1,l,mid);
		clr(u<<1|1,mid+1,r);
	}
	void upd(int u,int l,int r,int ql,int qr,pii x){
		if(ql<=l&&r<=qr){
			pd_(u,x);
			return ;
		}
		pd(u);
		int mid=l+((r-l)>>1);
		if(ql<=mid)upd(u<<1,l,mid,ql,qr,x);
		if(mid+1<=qr)upd(u<<1|1,mid+1,r,ql,qr,x);
	}
	pii Q(int u,int l,int r,int p){
		if(l==r)return tr[u];
		pd(u);
		int mid=l+((r-l)>>1);
		if(p<=mid)return Q(u<<1,l,mid,p);
		return Q(u<<1|1,mid+1,r,p);
	}
}ds2;
void main(){
	scanf("%d %d",&n,&m);
	for(int i=1;i<=n;i++)scanf("%d",&a[i]);
	for(int i=1;i<=m;i++)scanf("%d %d %d",&x[i],&l[i],&r[i]);
	dsu.Init(n),cnt=n;
	while(cnt>1){
		for(int i=1;i<=n;i++)mw[i]=intinf;
		ds2.clr(1,1,n);
		for(int i=1;i<=n;i++)ds1.upd(1,1,n,i);
		for(int i=1,p;i<=m;i++){
			auto it=ds1.Q(1,1,n,l[i],r[i]);
			p=it.first;
			if(dsu.find(p)==dsu.find(x[i]))p=it.second;
			if(p&&a[p]+a[x[i]]<mw[dsu.find(x[i])]){
				mw[dsu.find(x[i])]=a[p]+a[x[i]];
				mv[dsu.find(x[i])]=p;
			}
			ds2.upd(1,1,n,l[i],r[i],{x[i],0});
		}
		for(int i=1,p;i<=n;i++){
			auto it=ds2.Q(1,1,n,i);
			p=it.first;
			if(dsu.find(p)==dsu.find(i))p=it.second;
			if(p&&a[p]+a[i]<mw[dsu.find(i)]){
				mw[dsu.find(i)]=a[p]+a[i];
				mv[dsu.find(i)]=p;
			}
		}
		for(int i=1;i<=n;i++)if(mw[i]!=intinf&&dsu.meg(i,mv[i]))ans+=mw[i],cnt--;
	}
	printf("%lld\n",ans);
}
}
int main(){
	ax_by_c::main();
	return 0;
}
```
