## Preface

你敢跟我举行别样的码力大战吗？

~AC 后看题解发现这题是思维题。~

## Solution

考虑暴力维护点 $u$ 的答案。首先肯定要链剖，定义 $top_u$ 表示 $u$ 的链顶，$son_u$ 表示 $u$ 的重儿子。

定义如下标记：

- $allson_u$ 表示对 $u$ 整棵子树都有影响。

- $heavy_u$ 表示对点 $u$ 以及除了点 $u$ 的重儿子的子树都有贡献。

- 定义标记 $light_u$ 包含若干个二元组 $(val,x)$，表示对 $u$ 和除子节点 $x$ 以外的所有子树有影响。

- 定义标记 $pos_u$ 包含若干个三元组 $(val,x,y)$，表示对 $u$ 和除子节点 $x,y$ 以外的子树有影响。

- $pushup_u$ 为对 $u$ 所在链上的所有祖先（不包含自己），影响他们的 $heavy$ 标记。

- $pushupupdate_u$ 表示对 $u$ 所在链上所有祖先，影响他们的 $heavy$ 标记，且累加上到他们路径上的边的影响。

~终于写完定义了。~

对于每个操作 $(u,v)$。对于两点路径上的边，显然可以用如上标记维护。

具体地说就是设目前跳到 $u$，在 $pushup_u$ 打上标记，在 $light_u$ 打上 $x$ 为 $u$ 跳上来的节点的标记。而在 $u,v$ 在 $\text{LCA}$ 所在的链上相遇时，则要使用 $pos$ 标记，再用线段树维护 $heavy$ 标记。

对两点 $\text{LCA}(u,v)$ 到根节点，也可以维护，方法大致相似。

这样总共会打上 $\log n$ 个 $light$ 标记，$O(1)$ 个 $pos$ 标记，进行 $O(1)$ 次线段树操作。

打完标记最后下传时，对于 $light$ 标记，记录最大值和与最大值的 $x$ 不同的最大值（此时应该说次大值），即可实现均摊 $O(1)$，$pos$ 标记同理，只不过是分别记录 $x$ 不相同的最大值和 $y$ 不相同的最大值。

综上所述，时间复杂度 $O(n+q\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace SOLUTION{
	const int maxn=1e5+5;
	typedef pair<int,int> pii;
	vector<pii>e[maxn];
	int fa[maxn],siz[maxn],son[maxn],deep[maxn],dist[maxn];
	inline void prework(int u,int father){
		fa[u]=father;
		siz[u]=1;
		deep[u]=deep[father]+1;
		int maxx=0;
		for(pii i:e[u]){
			int v=i.first;
			if(v!=father){
				dist[v]=dist[u]+i.second;
				prework(v,u);
				siz[u]+=siz[v];
				if(siz[v]>maxx){
					maxx=siz[v];
					son[u]=v;
				}
			}
		}
	}
	int top[maxn],dfn[maxn],sign;
	inline void get_top(int u,int Top){
		top[u]=Top;
		dfn[u]=++sign;
		if(!son[u]){
			return;
		}
		get_top(son[u],Top);
		for(pii i:e[u]){
			int v=i.first;
			if(v!=fa[u]&&v!=son[u]){
				get_top(v,v);
			}
		}
	}
	vector<pii>light[maxn];
	class three_value{
		public:
			int a,b,c;
			three_value(int a,int b,int c):a(a),b(b),c(c) {}
			three_value() {}
	};
	vector<three_value>pos[maxn];
	int allson[maxn],heavy[maxn],pushup[maxn],pushup_update[maxn],ans[maxn];
	int tree[maxn<<2];
	inline void update(int u,int l,int r,int x,int y,int newval){
		if(x<=l&&r<=y){
			tree[u]=max(tree[u],newval);
			return;
		}
		int mid=(l+r)>>1;
		if(x<=mid){
			update(u<<1,l,mid,x,y,newval);
		}
		if(mid<y){
			update(u<<1|1,mid+1,r,x,y,newval);
		}
	}
	inline int query(int u,int l,int r,int x){
		int res=-0x3f3f3f3f;
		while(l!=r){
			res=max(res,tree[u]);
			int mid=(l+r)>>1;
			if(x<=mid){
				u<<=1;
				r=mid;
			}
			else{
				u=(u<<1|1);
				l=mid+1;
			}
		}
		return max(res,tree[u]);
	}
	inline int LCA(int u,int v){
		while(top[u]!=top[v]){
			if(deep[top[u]]<deep[top[v]]){
				u^=v,v^=u,u^=v;
			}
			u=fa[top[u]];
		}
		return (deep[u]<=deep[v])?(u):(v);
	}
	inline void solve_path(int u,int v){
		int lca=LCA(u,v);
		int dis=dist[u]+dist[v]-(dist[lca]<<1);
		int lastu=0,lastv=0;
		while(top[u]!=top[v]){
			if(deep[top[u]]<deep[top[v]]){
				u^=v,v^=u,u^=v;
				lastu^=lastv,lastv^=lastu,lastu^=lastv;
			}
			pushup[u]=max(pushup[u],dis);
			light[u].push_back(make_pair(dis,lastu));
			lastu=top[u];
			u=fa[top[u]];
		}
		if(deep[u]>deep[v]){
			u^=v,v^=u,u^=v;
			lastu^=lastv,lastv^=lastu,lastu^=lastv;
		}
		if(u==v){
			pos[u].push_back(three_value(dis,lastu,lastv));
		}
		else{
			pos[u].push_back(three_value(dis,lastu,son[u]));
			light[v].push_back(make_pair(dis,lastv));
		}
		if(dfn[u]+1<dfn[v]){
			update(1,1,sign,dfn[u]+1,dfn[v]-1,dis);
		}
		while(top[u]!=1){
			pushup_update[u]=max(pushup_update[u],dis);
			dis+=((dist[u]-dist[fa[top[u]]])<<1);
			u=top[u];
			light[fa[u]].push_back(make_pair(dis,u));
			u=fa[u];
		}
		pushup_update[u]=max(pushup_update[u],dis);
	}
	inline void pushdown_tag(int u){
		heavy[u]=max(heavy[u],query(1,1,sign,dfn[u]));
		for(pii i:e[u]){
			int v=i.first;
			if(v!=fa[u]){
				pushdown_tag(v);
			}
		}
		if(fa[u]&&top[u]!=u){
			pushup[fa[u]]=max(pushup[fa[u]],pushup[u]);
			pushup_update[fa[u]]=max(pushup_update[fa[u]],pushup_update[u]+((dist[u]-dist[fa[u]])<<1));
			heavy[fa[u]]=max(heavy[fa[u]],pushup[u]);
			heavy[fa[u]]=max(heavy[fa[u]],pushup_update[u]+((dist[u]-dist[fa[u]])<<1));
		}
	}
	inline void get_answer(int u){
		ans[u]=max(ans[u],max(allson[u],heavy[u]));
		int maxx=-0x3f3f3f3f,it=0,second=-0x3f3f3f3f;
		for(pii i:light[u]){
			ans[u]=max(ans[u],i.first);
			if(i.first>maxx){
				it=i.second;
				maxx=i.first;
			}
		}
		ans[u]=max(ans[u],maxx);
		for(pii i:light[u]){
			if(i.second!=it){
				second=max(second,i.first);
			}
		}
		for(pii i:e[u]){
			int v=i.first;
			if(v!=fa[u]){
				allson[v]=max(allson[v],allson[u]+(i.second<<1));
				if(v!=son[u]){
					allson[v]=max(allson[v],heavy[u]+(i.second<<1));
				}
				if(v!=it){
					allson[v]=max(allson[v],maxx+(i.second<<1));
				}
				else{
					allson[v]=max(allson[v],second+(i.second<<1));
				}
			}
		}
		int itb=0,third=-0x3f3f3f3f;
		maxx=-0x3f3f3f3f,second=-0x3f3f3f3f,it=0;
		for(three_value i:pos[u]){
			if(i.a>maxx){
				maxx=i.a;
				it=i.b;
				itb=i.c;
			}
		}
		ans[u]=max(ans[u],maxx);
		for(three_value i:pos[u]){
			if(i.b!=it&&i.c!=it){
				second=max(second,i.a);
			}
			if(i.b!=itb&&i.c!=itb){
				third=max(third,i.a);
			}
		}
		for(pii i:e[u]){
			int v=i.first;
			if(v!=fa[u]){
				if(v==it){
					allson[v]=max(allson[v],second+(i.second<<1));
				}
				else if(v==itb){
					allson[v]=max(allson[v],third+(i.second<<1));
				}
				else{
					allson[v]=max(allson[v],maxx+(i.second<<1));
				}
				get_answer(v);
			}
		}
	}
	inline int Main(){
		int n,m;
		cin>>n>>m;
		for(int i=1;i<n;++i){
			int u,v,w;
			cin>>u>>v>>w;
			e[u].push_back(make_pair(v,w));
			e[v].push_back(make_pair(u,w));
		}
		prework(1,0);
		get_top(1,1);
		memset(pushup,-0x3f,sizeof(pushup));
		memset(pushup_update,-0x3f,sizeof(pushup_update));
		memset(heavy,-0x3f,sizeof(heavy));
		memset(allson,-0x3f,sizeof(allson));
		memset(tree,-0x3f,sizeof(tree));
		for(int i=1;i<=m;++i){
			int u,v;
			cin>>u>>v;
			solve_path(u,v);
		}
		pushdown_tag(1);
		get_answer(1);
		int output=0x3f3f3f3f;
		for(int i=1;i<=n;++i){
			output=min(output,ans[i]);
		}
		cout<<output<<"\n";
		return 0;
	}
}
int main(){
	//freopen("p4886.in","r",stdin);
	//freopen("mine.out","w",stdout);
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	SOLUTION::Main();
	return 0;
}
```
