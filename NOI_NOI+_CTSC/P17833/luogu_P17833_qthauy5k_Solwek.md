设 $nxt_i$ 表示 $i$ 能到达的最右的点的下标是多少，然后 $i$ 向 $nxt_i$ 连边，这样会连出一个森林，我们对于每棵树分靠考虑即可。

题目里给的条件很奇怪，我们尝试用人话描述他。发现这个东西等价于什么呢，等价于，恰好存在一对：
$$a\to b\to d\ \ \ a\to c\to d$$

并且不存在任何

$$a\to b\to c\to d\ \ \ a\to e\to f\to d$$

其中箭头表示可以跳跃。

第一件事是在保证恰好有 $2$ 组合法解，第二件事是什么呢，你考虑 $a\to b\to c\to d$ 是沿着 $nxt$ 在跳，那么我们可以把 $e$ 调整为 $b$ 或者把 $f$ 调整为 $c$，调整完一定不劣，那么此时就至少有 $3$ 组解，一定不合法。

考虑我们从 $u$ 到 $v$ 肯定是沿着 $nxt$ 链尽可能向上跳，要超过 $v$ 了再跳到 $v$，这启发我们枚举链头分别计算上面和下面的贡献。

对于第一个限制，考虑下面，直接预处理 $a\to b\to d$ 有多少个 $c$ 满足条件，因为最多 $1$ 个所以记一下 $0,1$ 就行，考虑上面，我们只需要计算有多少个 $v$ 出现了 $0,1$ 次情况 $1$，简单分讨可以计算。

对于第二个限制，考虑下面，我们贪心的跳就能判断 $a\to b\to c\to d$ 是否存在情况 $2$，如果发现存在就把整个子树都扣掉即可。考虑上面，这个限制相当于最后一步要大于某个值，直接算就可以。

时间复杂度 $O(n)$。

复现的代码可以通过洛谷数据。

:::info[code]
```
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N=2000010;
vector<int>g[N];
int fa[N],vis[N],s[N][2],cnt[N],a[N];
int ans;
void dfs1(int u){
	for(int i=0;i<g[u].size();i++){
		int v=g[u][i];
		for(auto w:g[v]){
			cnt[w]=i;
		}
	}
	if(cnt[u]==0)s[u][0]=1;
	if(cnt[u]==1)s[u][1]=1;
	for(auto v:g[u]){
		dfs1(v);
		if(cnt[u]==0){
			s[u][0]+=s[v][0];
			s[u][1]+=s[v][1];
		}else if(cnt[u]==1)
			s[u][1]+=s[v][0];
	}
	if(fa[fa[u]]){
		int x=fa[u];
		int y=fa[x];
		int w=0;
		if(x==u+2){
			int p=fa[x-1];
			w=p-x;
		}else if(x>u+2){
			int p1=fa[x-1];
			int p2=fa[x-2];
			w=p1-p2;
		}
		ans+=w;
	}
	if(fa[fa[fa[u]]]){
		int f=fa[u];
		int x=fa[f];
		int y=fa[x];
		int lim=0;
		if(f!=u+1&&x!=f+1){
			if(fa[f-1]==x)lim=fa[x-1];
			else lim=fa[fa[f-1]];
		}
		if(lim==y)s[u][0]=s[u][1]=0;
	}
}
void dfs2(int u){
	for(auto v:g[u]){
		dfs2(v);
	}
	if(fa[fa[fa[u]]]){
		int f=fa[u];
		int x=fa[f];
		int y=fa[x];
		int lim=0;
		if(f!=u+1&&x!=f+1){
			if(fa[f-1]==x)lim=fa[x-1];
			else lim=fa[fa[f-1]];
		}
		int w0=0,w1=0;
		if(x==f+1){
			x=max(x,lim);
			w0=y-x;
		}else if(x==f+2){
			int p=fa[x-1];
			x=max(x,lim);
			p=max(p,lim);
			w0=y-p;
			w1=p-x;
		}else{
			int p1=fa[x-1];
			int p2=fa[x-2];
			p1=max(p1,lim);
			p2=max(p2,lim);
			w0=y-p1;
			w1=p1-p2;
		}
		ans+=w1*s[u][0]+w0*s[u][1];
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	int c,t;
	cin>>c>>t;
	while(t--){
		int n,d;
		cin>>n>>d;
		for(int i=1;i<=n;i++){
			cin>>a[i];
		}
		int j=1;
		for(int i=1;i<=n;i++){
			while(j+1<=n&&a[j+1]-a[i]<=d)j++;
			if(j==i)vis[i]=1;
			else fa[i]=j,g[j].push_back(i);
		}
		for(int i=1;i<=n;i++){
			if(vis[i]){
				dfs1(i);
				dfs2(i);
			}
		}
		cout<<ans<<'\n';
		ans=0;
		for(int i=1;i<=n;i++){
			g[i].clear();
			fa[i]=s[i][0]=s[i][1]=cnt[i]=vis[i]=0;
		}
	}
	return 0;
} 
```
:::
