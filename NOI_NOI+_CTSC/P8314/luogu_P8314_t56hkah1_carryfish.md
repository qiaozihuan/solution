# 前话：

感觉评不上紫啊，场切祭。

# 题意：

给你 $n$ 个点的一棵树，往上面敲定最多 $k$ 个点为特殊点，使得树上的所有点距离与它最近的特殊点的最大距离最小。

# 思路：

首先，对这一类最大值最小的题目应该要有一个二分答案的直觉，这种题一般都是通过二分答案来解决。

那首先，让我们想想这道题的二分答案该怎么写。

首先就是主函数里面的二分答案环节，首先让我们想想这道题该二分的是什么，既然二分的是答案那我们就二分一下每个社区到最近公园的距离的最大值的最小值吧。

然后我们来解决 `check` 函数。

首先让我们想想，在敲定了每个社区到最近公园的距离的最大值的最小值后，我们建造公园的策略。

我们要尽可能不“浪费”这些公园的名额，更准确的说，将这些公园利用到极致。

对此可以先做做这道题 [P2279 [HNOI2003] 消防局的设立](https://www.luogu.com.cn/problem/P2279)。

如果你做完了那道题，那让我们看回这道题。

还是使用 `dfs`，我们处理到一个节点时，先处理完它下面的节点，然后看回这个节点。

是否必要在这个节点建造公园？

可以发现，如果不在这个地方建造公园的情况下可以通过在它上面的节点建造公园使得它的子树仍然合法的话，那我们没有必要在它这里建造公园，因为在它上面的节点那里建造公园可以惠及更多的节点。

那么贪心的思路想完，接下来就是代码实现了，代码实现直接 `dfs` 就可以啦！

那就是你们最讨厌的环节：

# AC code:

:::success[AC code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=200005,INF=4e18,H=1e15;
int n,k,head[N],to[2*N],nxt[2*N],tot;
int wt[2*N],pr[N],pw[N],q[N],qh,qt;
int mn[N],mx[N],gg[N],ccnt;
bool used[N];
void add(int u,int v,int w){
	to[++tot]=v;
	wt[tot]=w;
	nxt[tot]=head[u];
	head[u]=tot;
}
int check(int mid,bool rec){
	for(int i=1;i<=n;++i){
		mn[i]=INF;
		mx[i]=0;
	}
	int cnt=0;
	if(rec)ccnt=0;
	for(int idx=n-1;idx>=0;--idx){
		int u=q[idx];
		if(mn[u]!=INF&&mx[u]!=-INF&&mn[u]+mx[u]<=mid){
			mx[u]=-INF;
		}
		bool flag=false;
		if(mx[u]>=mid){
			flag=true;
		}else if(pr[u]!=0&&mx[u]!=-INF&&mx[u]+pw[u]>mid){
			flag=true;
		}
		if(flag){
			mn[u]=0;
			mx[u]=-INF;
			++cnt;
			if(rec)gg[ccnt++]=u;
		}
		if(pr[u]!=0){
			int p=pr[u];
			int w=pw[u];
			if(mn[u]!=INF){
				if(mn[u]+w<mn[p])mn[p]=mn[u]+w;
			}
			if(mx[u]!=-INF){
				if(mx[u]+w>mx[p])mx[p]=mx[u]+w;
			}
		}
	}
	if(mx[1]!=-INF){
		++cnt;
		if(rec)gg[ccnt++]=1;
	}
	return cnt;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin>>n>>k;
	tot=0;
	for(int i=1;i<=n;++i)head[i]=0;
	for(int i=0;i<n-1;++i){
		int a,b,w;cin>>a>>b>>w;
		add(a,b,w);add(b,a,w);
	}
	qh=qt=0;
	q[qt++]=1;
	pr[1]=0;
	while(qh<qt){
		int u=q[qh++];
		for(int e=head[u];e;e=nxt[e]){
			int v=to[e];
			if(v!=pr[u]){
				pr[v]=u;
				pw[v]=wt[e];
				q[qt++]=v;
			}
		}
	}
	int l=0,r=H,ans=r;
	while(l<=r){
		int mid=l+(r-l)/2;
		int cnt=check(mid,false);
		if(cnt<=k){
			ans=mid;
			r=mid-1;
		}else{
			l=mid+1;
		}
	}
	check(ans,true);
	if(ccnt<k){
		for(int i=1;i<=n;++i)used[i]=false;
		for(int i=0;i<ccnt;++i)used[gg[i]]=true;
		for(int i=1;i<=n&&ccnt<k;++i){
			if(!used[i]){
				gg[ccnt++]=i;
				used[i]=true;
			}
		}
	}
	cout<<ans<<'\n';
	for(int i=0;i<k;++i){
		if(i>0)cout<<' ';
		cout<<gg[i];
	}
	cout<<'\n';
	return 0;
}
```
:::

完结撒花！
