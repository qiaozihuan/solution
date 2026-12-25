设 $f(i,j)$ 表示把以 $i$ 为根子树，距离 $i$ 为 $j$ 的节点染黑的最小代价。

转移显然是 $f(i,j)=\min\{a_j,\sum\limits_{v\in son(i)}f(v,j+1)\}$。

我们使用长剖优化 dp，每次继承长儿子所在状态的内存。

对于 $\min$ 后面那项的转移，直接把短儿子暴力合并。关键在于 $\min$ 前面那项，如果每次都遍历一遍长链，复杂度就是 $O(n^2)$ 的了。

但是并不是每次转移都要很着急地去把 $\min$ 取掉。由于 $\min$ 有结合律，只要没有第二个转移的加法干扰，我们可以把若干次求 $\min$ 打包在一起处理。正好第二个转移的时候把这些 $\min$ 一起算进去。

具体地，发现如果没有短儿子合并，某个节点应该会有更新 $f(i,j)\leftarrow\min\{f(i,j),a_j,a_{j-1},a_{j-2},\cdots\}$。这是因为每次走到父节点都要取一次 $\min$，刚好合并起来就是一段连续区间的 $\min$。

于是写一个 st 表就可以了。时间复杂度 $O(n\log n)$，瓶颈在于 st 表预处理。如果写 $O(n)-O(1)$ RMQ 可以做到线性。

看代码应该会清楚一些。注意一个长链结束之后，也要把打包处理的 $\min$ 处理掉。

### 代码

```cpp
#include<bits/stdc++.h>
#define File(a) freopen(#a".in","r",stdin);freopen(#a".out","w",stdout)
#define ll long long
#define F(i,a,b) for(int i(a),i##i##end(b);i<=i##i##end;++i)
#define R(i,a,b) for(int i(a),i##i##end(b);i>=i##i##end;--i)
#define fi first
#define se second
using namespace std;
void clr(vector<int>&qwq){
	vector<int>qaq;
	qwq.swap(qaq);
}
const int MAXN=1e5+5,INF=2e9;
int n,a[MAXN],st[20][MAXN];
ll mn(int l,int r){
	if(l>r) return INF;
	int len=__lg(r-l+1);
	return min(st[len][l],st[len][r-(1<<len)+1]);
}
vector<int>g[MAXN];
int len[MAXN],son[MAXN];
void dfs1(int now,int f){
	len[now]=0;son[now]=0;
	for(int i:g[now]) if(i!=f){
		dfs1(i,now);
		if(len[now]<len[i]+1) len[now]=len[i]+1,son[now]=i;
	}
}
int ptr;
pair<ll,int> datapool[MAXN],*dp[MAXN];
void dfs2(int now,int f,bool heavy){
	if(!heavy){
		dp[now]=datapool+ptr;
		ptr+=len[now]+1;
	}
	if(son[now]) dp[son[now]]=dp[now]+1,dfs2(son[now],now,1);
	dp[now][0]={a[0],1};
	for(int i:g[now]) if(i!=f&&i!=son[now]){
		dfs2(i,now,0);
		F(j,0,len[i]){
			dp[now][j+1].fi=min(dp[now][j+1].fi,mn(dp[now][j+1].se,j));
			dp[now][j+1].se=j+1;
			dp[now][j+1].fi+=dp[i][j].fi;
		}
	}
	if(!heavy) F(i,0,len[now]){
		dp[now][i].fi=min(dp[now][i].fi,mn(dp[now][i].se,i));
		dp[now][i].se=i+1;
	}
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0),cout.tie(0);
	int T;
	for(cin>>T;T;--T){
		cin>>n;
		F(i,0,n-1) cin>>a[i],st[0][i]=a[i];
		F(i,1,19) F(j,0,n-1-(1<<i)+1) st[i][j]=min(st[i-1][j],st[i-1][j+(1<<(i-1))]);
		F(i,1,n-1){
			int u,v;
			cin>>u>>v;
			g[u].push_back(v);g[v].push_back(u);
		}
		dfs1(1,0);
		ptr=0;
		dfs2(1,0,0);
		ll ans=0;
		F(i,0,len[1]) ans+=dp[1][i].fi;
		cout<<ans<<"\n";
		F(i,1,n) clr(g[i]);
	} 
	return 0;
}
```
