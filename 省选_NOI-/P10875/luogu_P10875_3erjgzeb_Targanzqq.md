先说个事情，题解我一篇都没看懂，于是尝试自己肝，但还是要严肃感谢题解提供的思路。

首先我们发现，没有割边就意味着存在从 $u$ 到 $v$ 的两条路径不交，也就是 $u$ 和 $v$ 在环上。因此我们考虑加边，每次加的边都会使一个新环出现，然后我们处理环上的信息。

此时我们发现，要保证其他边都已经加入，那就意味着这个环连接的点都已联通，那么不难发现一棵按照顺序加边进行 kruskal 算法得到的生成树是满足这个性质的。因此我们只需要考虑非树边就可以，因为两个点之间树边已经在前面加过才会使它们联通。

然后我们考虑每条非树边，如果它可以“覆盖”一条链，且这条链不存在于其他任何环里面，那么它就是有贡献的。考虑一种暴力做法，就是枚举这条链上的点，如果与它相关的询问在这条链上，那么答案就是新加的边的编号，到这里应该没有难点。

然而这种暴力可行吗？我们发现，每次跑一条链，如果我们把链上的点缩成一个点集，用其中一个点代表它，此时若链长为 $len$，点的数量就会减少 $len-1$，因此这部分加起来应该是 $O(n)$ 的，没有问题。

然后考虑合并信息，我们采用启发式合并，每次将小的点集合并进大的点集，这样一个点所在集合的大小每次至少翻倍，这样每个点都至多合并 $O(\log n)$ 次，总时间复杂度就是 $O(n\log n)$ 的，也没有问题。

然后说一些细节部分的处理技巧：

- 我们可以先找出原树中的 $\operatorname{lca}(u,v)$，然后分别从 $u$ 和 $v$ 每向上合并一次就判断 $u$ 或 $v$ 与 $\operatorname{lca}(u,v)$ 所在的点集是否相同。

- 我们可以对于每个点集记录**深度最小**的点，每次向上跳的时候就去找**这个点的父亲**所在的点集就可以。

- 一定要注意什么时候使用**当前点**的编号，什么时候使用**代表当前点所在点集的点**的编号。

- 代表点集的点是代表合并前**较大**点集的点，因此点集内**深度最小**的点**不一定**代表这个点集，所以我们需要把这两个点对应起来。

```cpp
#include<bits/stdc++.h>
#define int long long
#define mp make_pair
#define fi first
#define se second
#define lb lower_bound
#define fr front()
#define pii pair<int,int>
using namespace std;

int n,m,q,u[300005],v[300005],fa[300005],ans[300005],top[300005];
int ins[300005],dep[300005],sz[300005],to[300005];
vector<int> t[300005],in[300005];
vector<pii> ask[300005];

int find(int a){
    if(fa[a]==a)return a;
    return fa[a]=find(fa[a]);
}

void dfs(int u,int f,int d){
    fa[u]=f;dep[u]=d;
    sz[u]=1;to[u]=u;top[u]=u;
    for(auto i:t[u]){
        if(i==f)continue;
        dfs(i,u,d+1);
    }
}

struct LCA{
	int f[300005][25];
	void pre(){
		for(int i=1;i<=n;i++)f[i][0]=fa[i];
		for(int j=1;j<=19;j++){
			for(int i=1;i<=n;i++){
				f[i][j]=f[f[i][j-1]][j-1];
			}
		}
	}
	int query(int a,int b){
		if(dep[a]<dep[b])swap(a,b); 
		for(int j=19;j>=0;j--){
			if(dep[f[a][j]]>=dep[b])a=f[a][j];
		}
		if(a==b)return a;
		for(int j=19;j>=0;j--){
			if(f[a][j]!=f[b][j])a=f[a][j],b=f[b][j];
		}
		return f[a][0];
	}
}lca;

void merge(int u,int v,int num){
	if(dep[top[u]]<dep[top[v]])top[v]=top[u];
	else top[u]=top[v];
    if(sz[u]<sz[v])swap(u,v);
    for(auto i:in[v]){
        in[u].push_back(i);to[i]=u;
        for(auto j:ask[i]){
            if(to[j.fi]==to[u]&&!ans[j.se])ans[j.se]=num;
        }
    }
    in[v].clear();sz[u]+=sz[v];
}

signed main(){
    ios::sync_with_stdio(false);
    cin>>n>>m;
    for(int i=1;i<=n;i++)fa[i]=i;
    for(int i=1;i<=m;i++)cin>>u[i]>>v[i];
    for(int i=1;i<=m;i++){
        int fau=find(u[i]),fav=find(v[i]);
        if(fau!=fav){
            fa[fau]=fav;ins[i]=1;
            t[u[i]].push_back(v[i]);
            t[v[i]].push_back(u[i]);
        }
    }
    dfs(1,0,1);lca.pre();
    cin>>q;
    for(int i=1;i<=q;i++){
        int u,v;cin>>u>>v;
        ask[u].push_back(mp(v,i));
        ask[v].push_back(mp(u,i));
    }
    for(int i=1;i<=n;i++)in[i].push_back(i);
    for(int i=1;i<=m;i++){
        if(ins[i])continue;
        u[i]=to[u[i]];v[i]=to[v[i]];
        int l=lca.query(u[i],v[i]);
        while(to[v[i]]!=to[l]){
            int nxt=to[fa[top[v[i]]]];
            merge(v[i],nxt,i);v[i]=to[nxt];
		}
        while(to[u[i]]!=to[l]){
            int nxt=to[fa[top[u[i]]]];
            merge(u[i],nxt,i);u[i]=to[nxt];
		}
    }
    for(int i=1;i<=q;i++){
    	if(ans[i]==0)cout<<-1<<"\n";
    	else cout<<ans[i]<<"\n";
	}
}
