显然，首先应该建出圆方树。

先计算根节点（当做 $1$ 号节点）的答案。考虑 $dp_i$ 表示 $i$ 子树内从 $i$ 开始传，期望有多少人能把消息传到他那里。

圆点的转移是容易的，考虑方点。先用前后缀和算出正半环和反半环传送到的点数量的期望。减去所有人之间都互相传送了的概率乘点数即可。具体转移见代码。

考虑换根 dp 计算所有节点的答案。圆点的换根也是容易的。如果说一个方点周围只有两个点，可以直接把父亲节点的值乘上传送了的概率加到子节点中。否则还是按照被正半环传送到的期望加反半环传送到的期望减所有人之间都互相传送了的概率乘点数来计算答案。观察到转一个点时，正半环的期望相当于乘上一条边出现的概率并减去某个点转一圈的概率。反半环类似。然后就可以直接做了。转移见代码。

总复杂度 $O(n\log n)$ 或 $O(n)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define mid ((l+r)>>1)
using namespace std;
const int mod=998244353;
int qp(int a,int b){
	int ans=1;
	while(b){
		if(b&1) (ans*=a)%=mod;
		(a*=a)%=mod;
		b>>=1;
	}
	return ans;
}
vector<int> vc[300005];
vector<int> tr[600005];
int dfn[300005],low[300005],cnt,stk[300005],top,scc=0,n;
int val[600005];
map<int,int> mp[300005];
void dfs(int now,int fa){
	dfn[now]=low[now]=++cnt;
	stk[++top]=now;
	for(auto v:vc[now]){
		if(v==fa) continue;
		if(!dfn[v]){
			dfs(v,now);
			if(low[v]>=dfn[now]){
				scc++;
				tr[scc].push_back(now);
				tr[now].push_back(scc);
				if(stk[top-1]!=now) val[scc]=mp[stk[top]][now];
				else val[scc]=1;
				while(stk[top]!=now){
					tr[scc].push_back(stk[top]);
					tr[stk[top]].push_back(scc);
					(val[scc]*=mp[stk[top-1]][stk[top]])%=mod;
					top--;
				}
			}
		}
		low[now]=min(low[now],low[v]);
	}
}
int pre[600005],suf[600005],sum[600005],dp[600005],ans[600005];
int tmp[600005];
void dfs1(int now,int fa){//第一次 dfs
	if(now<=n){
		for(auto v:tr[now]){
			if(v==fa) continue;
			dfs1(v,now);
			(dp[now]+=dp[v])%=mod;
		}
		(dp[now]+=1)%=mod;
	}
	else{
		for(auto v:tr[now]){
			if(v==fa) continue;
			dfs1(v,now);
			(sum[now]+=dp[v])%=mod;
		}
		for(int i=tr[now].size()-1;i>=1;i--) pre[now]=((pre[now]+dp[tr[now][i]])*mp[tr[now][i]][tr[now][i-1]])%mod;
		for(int i=1;i<tr[now].size();i++) suf[now]=((suf[now]+dp[tr[now][i]])*mp[tr[now][i]][tr[now][(i+1)%tr[now].size()]])%mod;
		dp[now]=(pre[now]+suf[now]+mod-sum[now]*val[now]%mod)%mod;
	}
}
void dfs2(int now,int fa){//第二次 dfs（换根）
	if(now<=n){
		ans[now]=dp[now];
		for(auto v:tr[now]){
			if(v==fa) continue;
			(dp[now]+=mod-dp[v])%=mod;
			dfs2(v,now);
			(dp[now]+=dp[v])%=mod;
		}
	}
	else{
		if(tr[now].size()==2){
			(dp[tr[now][1]]+=dp[fa]*mp[tr[now][0]][tr[now][1]])%=mod;
			dfs2(tr[now][1],now);
			return ;
		}
		(sum[now]+=dp[fa])%=mod;
		for(int i=tr[now].size()-1;i>=1;i--){
			pre[now]=((pre[now]+dp[tr[now][(i+1)%tr[now].size()]])*mp[tr[now][i]][tr[now][(i+1)%tr[now].size()]]+mod-dp[tr[now][i]]*val[now]%mod)%mod,(tmp[tr[now][i]]+=pre[now])%=mod;
		}
		for(int i=1;i<tr[now].size();i++){
			suf[now]=((suf[now]+dp[tr[now][i-1]])*mp[tr[now][i]][tr[now][i-1]]+mod-dp[tr[now][i]]*val[now]%mod)%mod,(tmp[tr[now][i]]+=suf[now])%=mod;
		}
		for(auto v:tr[now]){
			if(v==fa) continue;
			int tp=(tmp[v]+mod-(sum[now]+mod-dp[v])*val[now]%mod)%mod;
			(dp[v]+=tp)%=mod;
			dfs2(v,now);
		}
	}
}
signed main(){
	int m,t; cin>>n>>m>>t;
	for(int i=1;i<=m;i++){
		int u,v,p,q; cin>>u>>v>>p>>q;
		(p*=qp(q,mod-2))%=mod;
		mp[u][v]=mp[v][u]=p;
		vc[u].push_back(v);
		vc[v].push_back(u);
	}
	scc=n;
	dfs(1,0);
	dfs1(1,0);
	dfs2(1,0);
	while(t--){
		int p; cin>>p;
		cout<<ans[p]<<"\n";
	}
	return 0;
}
```
