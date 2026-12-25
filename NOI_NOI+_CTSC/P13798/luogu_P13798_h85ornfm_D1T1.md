题目即求 $\displaystyle\argmin_{i=1}^{n}t_i\times T+p_i\times P$，那么将每组 $(t_i,p_i)$ 视为一条直线 $y=t_ix+p_i$，则求的就是与 $x=\dfrac{T}{P}$ 交点 $y$ 轴最大的线的编号，李超线段树即可。时间复杂度 $\mathcal O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,a[500005],b[500005],x,y,res,pos,cnt;
double p[500005],q[500005];
struct ee{
	int k,b,id;
	pair<double,int>calc(int x){return{k*q[x]+b,-id};}
}e[500005];
class LC_Tree{public:
	int tg[2000005];
	void upd(int x,int l,int r,int u){
		int&v=tg[x];
		if(!v){v=u;return;}
		int mid=l+r>>1;
		if(e[v].calc(mid)<e[u].calc(mid))swap(u,v); 
		if(e[v].calc(l)<e[u].calc(l))upd(x<<1,l,mid,u);
		if(e[v].calc(r)<e[u].calc(r))upd(x<<1|1,mid+1,r,u);
	}
	void query(int u,int l,int r,int x){
		if(e[res].calc(x)<e[tg[u]].calc(x))res=tg[u];
		if(l==r)return;
		int mid=l+r>>1;
		if(x<=mid)query(u<<1,l,mid,x);
		else query(u<<1|1,mid+1,r,x); 
	}
}t;
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++)cin>>a[i]>>b[i],e[i]={a[i],b[i],i};
	for(int i=1;i<=n;i++)if(!pos||a[i]>a[pos])pos=i;
	for(int i=1;i<=m;i++){cin>>x>>y;if(!y)p[i]=-1;else p[i]=1.0*x/y,q[++cnt]=p[i];}
	sort(q+1,q+cnt+1);
	for(int i=1;i<=n;i++)t.upd(1,1,cnt,i);
	for(int i=1;i<=m;i++){
		if(p[i]==-1){cout<<pos<<"\n";continue;}
		int x=lower_bound(q+1,q+cnt+1,p[i])-q;
		res=0,t.query(1,1,cnt,x),cout<<res<<"\n";
	}
}
```
