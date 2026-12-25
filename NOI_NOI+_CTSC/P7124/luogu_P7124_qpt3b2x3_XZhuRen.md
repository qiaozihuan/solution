喵喵分治。

dfn 序列上：

对于中点 $dfn_u=mid$ 拿出来，不断跳 $fa_u$ 直到不合法，则这个区间要处理的问题就是所有 $u$ 及其祖先的的问题（合法时）。

由于祖先到 $u$ 的区间 $[l,r]$ 的 $l$ 单调不降，$r$ 单调不增，所以区间内直接按照顺序线性即可。

挖掉 $mid$ 之后递归两边即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5;
struct edge{int u,v,nxt;}g[N*2];
int head[N],tote=0;
void ae(int u,int v){g[++tote]=(edge){u,v,head[u]};head[u]=tote;}
int n;
int fa[N];
int dfn[N],mxd[N],dfns[N],tdfn=0;
void dfs(int u,int Fa){
	fa[u]=Fa;
	dfn[u]=++tdfn,dfns[tdfn]=u;
	for(int e=head[u],v;e;e=g[e].nxt){
		v=g[e].v;if(v==Fa)continue;
		dfs(v,u);
	}
	mxd[u]=tdfn;
}
void init(){
	for(int u=1;u<=n;u++)head[u]=0;tote=0;tdfn=0;
	for(int u=2,v;u<=n;u++){
		scanf("%d",&v);
		ae(u,v),ae(v,u);
	}
	dfs(1,0);
}
int stk[N],ll[N],rr[N],top=0;
int tp=0;
#define mid ((l+r)>>1)
void solve(int l,int r){
	if(l>r)return;
	top=tp=0;
	int u=dfns[mid];
	int lt=mid,rt=mxd[dfns[mid]];
	while(lt>=l&&rt<=r){
		stk[++top]=u,ll[top]=lt,rr[top]=rt;
		u=fa[u],lt=dfn[u],rt=mxd[u];
	}
	lt=l,rt=r;
	while(top){
		while(lt<ll[top]){
			++tp;
			printf("+%d",dfns[lt++]);
		}
		while(rt>rr[top]){
			++tp;
			printf("+%d",dfns[rt--]);
		}
		printf("=%d",stk[top--]);
	}
	while(tp--)printf("-");
	printf("+%d",dfns[mid]);
	for(int i=l;i<mid;i++)
		printf("+%d",dfns[i]);
	solve(mid+1,r);
	for(int i=l;i<mid;i++)printf("-");
	for(int i=mid+1;i<=r;i++)
		printf("+%d",dfns[i]);
	solve(l,mid-1);
	for(int i=mid+1;i<=r;i++)printf("-");
	printf("-");
}
void work(){
	solve(1,n);
	printf("!\n");
}
int main(){
	while(scanf("%d",&n)!=EOF){
		init();
		work();
	}
	return 0;
}
```
