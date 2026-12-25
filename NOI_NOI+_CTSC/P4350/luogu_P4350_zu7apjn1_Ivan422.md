题目大意：给你一个带权无向图，再给你一些查询，每一次查询相互独立。每一次查询会给你一个值 $p$，删去权值 $<p$ 的边，然后删去孤点，再删去不为自环的度数为 $2$ 的点。查询剩下多少个点多少条边。

问题既然不强制在线，那我们考虑把查询放入边中当做动态增加边动态查询的问题来做。我们可以直接开一个 $r0$ 变量记录孤点，然后开一个变量 $r2$ 记录度数为 $2$ 的点。但是我们考虑自环判断。我们发现，一个大环会不断收缩变成一个自环。所以我们可以维护环数量，推出答案。

对于第一问，答案就是总点数 $n$ 减去孤点 $r0$，减去度数为 $2$ 的点 $r2$，有 $rr$ 个大环最后会缩回 $rr$ 个自环，要加回去。所以最后第一问的答案就是 $n-r0-r2-rr$ 个。

对于第二问，答案就是总边数 $re$ 减去度数为 $2$ 的点贡献的删边，再加上环的贡献，答案就是 $re-r2+rr$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=3e5+10;
struct oper{
	int ty;
	int u,v,w;
	int qd;
}o[N<<1];
bool operator<(oper x,oper y){
	if(!(x.w^y.w)) return x.ty<y.ty;
	return x.w>y.w;
}
int fa[N],sz[N],cc[N];
int r2,r0,rr,re;
int n,m,q,ans[2][N],deg[N];
int find(int x){
	return(x==fa[x]?x:find(fa[x]));
}
void join(int ou,int ov,int u,int v){
	if(sz[u]>sz[v])
		swap(ou,ov),
		swap(u,v);
	rr-=cc[u]==sz[u], cc[u]+=deg[ou]==1, cc[u]-=deg[ou]==2;
	rr-=cc[v]==sz[v], cc[v]+=deg[ov]==1, cc[v]-=deg[ov]==2;
	sz[v]+=sz[u];
	cc[v]+=cc[u];
	fa[u]=v;
	rr+=cc[v]==sz[v];
	return;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++)
		fa[i]=i,
		sz[i]=1;
	for(int i=1;i<=m;i++){
		int u,v,w;
		cin>>u>>v>>w;
		o[i]={0,u,v,w,0};
	}
	cin>>q;
	for(int i=1;i<=q;i++){
		int w;
		cin>>w;
		o[m+i]={1,0,0,w,i};
	}
	sort(o+1,o+m+q+1);
	r0=n;
	for(int i=1;i<=m+q;i++){
		if(o[i].ty){
			ans[0][o[i].qd]=n-r2-r0+rr;
			ans[1][o[i].qd]=re-r2+rr; // except lonely node r0
//			cout<<"get ans of "<<o[i].qd<<"\n"; 
		}else{ // respawn an edge
			int u=o[i].u,v=o[i].v;
			int fu=find(u),fv=find(v);
			r0-=!deg[u], r2+=deg[u]==1, r2-=deg[u]==2;
			r0-=!deg[v], r2+=deg[v]==1, r2-=deg[v]==2;
			if(fu^fv)
				join(u,v,fu,fv);
			else{
				rr-=sz[fu]==cc[fu];
				cc[fu]+=deg[u]==1, cc[fu]-=deg[u]==2;
				cc[fv]+=deg[v]==1, cc[fv]-=deg[v]==2;
				rr+=sz[fu]==cc[fu];
			}
			deg[u]++,
			deg[v]++;
			re++;
//			cout<<"make "<<o[i].u<<" => "<<o[i].v<<"\n";
//			cout<<"r0="<<r0<<"\n";
//			cout<<"r2="<<r2<<"\n";
//			cout<<"rr="<<rr<<"\n";
//			cout<<"re="<<re<<"\n";
		}
	}
	for(int i=1;i<=q;i++)
		cout<<ans[0][i]<<" "<<ans[1][i]<<"\n";
	return 0;
}
```
