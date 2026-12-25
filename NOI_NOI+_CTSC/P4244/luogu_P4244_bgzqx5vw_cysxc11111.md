[题目传送门](https://www.luogu.com.cn/problem/P4244)

------------
#### 题目大意

无向图仙人掌求直径，即这张图相距最远的两个点的距离，距离为两个点之间的最短路长度。

#### 做题思路

如果是一棵树，那么直接用 $d(x)$ 来表示点 $x$ 往下的儿子到 $x$ 的最长距离，每次用最长和次长距离更新答案即可。

但是仙人掌图是存在环的，所以需要把环上的情况全部存在第一次发现环的这个根节点上。如何存呢，大概的意思就是先将环上的点一次保存，用尺取的方法不断地去用**环上最远的两个点之间的距离**（加上这些点向外延伸的距离）去更新答案。最后再把通过这个环可以到达的最远距离更新在根节点上，这个根节点可以再去更新其他值。

#### 完整代码

如果以上仍然不懂可以结合代码帮助理解。

```cpp
#include<bits/stdc++.h>
#define rep(i,a,b) for(int i = (int)a;i<=(int)b;i++)
#define rep_e(i,u,v) for(int i=head[u],v=to[i];~i;i=nex[i],v=to[i])
using namespace std;
typedef long long ll;
const int maxn=50005;
const int maxm=2000005;
int n,m,low[maxn],dfn[maxn],d[maxn];
int head[maxn],to[maxm],nex[maxm],cnt,ans;
int a[maxn*2],st[maxn*2],ct,dep[maxn],fa[maxn];
void add(int u,int v){
	to[cnt]=v;nex[cnt]=head[u];
	head[u]=cnt++;
}
void deal(int rt,int x){
	int tot=dep[x]-dep[rt]+1,tmp=tot;
	for(int i=x;i!=rt;i=fa[i]){
		a[tmp--]=d[i];
	}
	a[tmp]=d[rt];
	rep(i,1,tot) a[tot+i]=a[i];
	st[1]=1;
	int l=1,r=1;
	rep(i,2,2*tot){
		while(l<=r&&i-st[l]>tot/2) l++;
		ans=max(ans,a[i]+i+a[st[l]]-st[l]);
		while(l<=r&&a[st[r]]-st[r]<=a[i]-i) r--;
		st[++r]=i;
	}
	rep(i,2,tot) d[rt]=max(d[rt],a[i]+min(i-1,tot-(i-1)));
}
void dfs(int u,int f){
	low[u]=dfn[u]=++ct;
	rep_e(i,u,v){
		if(v==f) continue;
		if(!dfn[v]){
			fa[v]=u; dep[v]=dep[u]+1;
			dfs(v,u); low[u]=min(low[v],low[u]);
		}
		else low[u]=min(low[u],dfn[v]);
		if(dfn[u]<low[v]){             
			ans=max(ans,d[u]+d[v]+1);
			d[u]=max(d[u],d[v]+1);
		}
	}
	rep_e(i,u,v)
	if(fa[v]!=u&&dfn[u]<dfn[v])
		deal(u,v);
	
}
int main(){
	memset(head,-1,sizeof(head));
	scanf("%d%d",&n,&m);
	rep(o,1,m){
		int k,x,y; scanf("%d",&k);
		scanf("%d",&x);
		rep(i,2,k){
			scanf("%d",&y);
			add(x,y); add(y,x); x=y;
		}
	}
	dep[1]=1;
	dfs(1,-1);
	printf("%d\n",ans);
	return 0;
}
```

这道紫题其实还算是比较水的，~~求管理员通过~~。
