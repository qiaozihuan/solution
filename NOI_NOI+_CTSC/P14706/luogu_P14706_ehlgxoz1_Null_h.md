## 前言

题面翻译错了何意味？

## 思路

注意是到特殊点后将幸福度赋值为 $k$。

考虑对于某个点 $u$，尝试刻画它的最终方案，其中至少一定去若干的特殊点，我们考虑最后一个。发现这个特殊点一定在 $u$ 的一个祖先 $v$ 的子树里，并且必定是这个子树里带权深度最小的那个，这个可以简单处理。

那么方案被分为这样几段：根到 $v$，$v$ 到特殊点一个来回，$v$ 到 $u$。$v$ 的选取只要考虑这一条到根链上的所有点，对于每种 $v$ 的选取方案，可以算出它会造成的代价，以及 $u$ 的深度为多少时可以选择它。

我们显然可以将算出来的临界深度当做权值，维护一个数据结构在 dfs 的过程中每次做后缀查询即可，注意每个时刻只能维护到根链上的信息，所以需要撤销。

代码中翻转了一下用树状数组维护，非常精简。

## 代码
```
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define fo(i,x,y) for(int i=x;i<=y;i++)
#define re(i,x,y) for(int i=x;i>=y;i--)
#define cmin(a,b) a=min(a,b)
#define cmax(a,b) a=max(a,b)
const int N=3e5+10,INF=1e17;
vector<pair<int,int>> h[N];
int n,k,ans[N],s[N],is[N],d[N],cnt,c[N],t[N];
void dfs(int u,int fa){
	if(is[u])s[u]=u;
	else s[u]=0;
	c[++cnt]=k-d[u];
	for(auto [v,w]:h[u]){
		if(v==fa)continue;
		d[v]=d[u]+w;
		dfs(v,u);
		if(d[s[u]]>d[s[v]])s[u]=s[v];
	}
}
int to(int x){
	return lower_bound(c+1,c+1+cnt,x)-c;
}
vector<pair<int,int>> now;
vector<vector<pair<int,int>>> his;
void upd(int x,int y){
	for(;x<=cnt+1;x+=x&-x){
		now.push_back({x,t[x]});
		cmin(t[x],y);
	}
}
int ask(int x){
	int ans=INF;
	for(;x;x-=x&-x){
		cmin(ans,t[x]);
	}
	return ans;
}
void Back(){
	for(auto [x,y]:his.back())t[x]=y;
	his.pop_back();
}
void qu(int u){if(!ans[u])ans[u]=min(INF,ask(to(k-d[u]))+d[u]);}
void dfs1(int u,int fa){
	qu(s[u]);
	qu(u);
	now.clear();
	upd(to(d[s[u]]-d[u]*2),ans[s[u]]+d[s[u]]-d[u]*2);
	his.push_back(now);
	for(auto [v,w]:h[u]){
		if(v==fa)continue;
		dfs1(v,u);
	}
	Back();
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>k;
	fo(i,1,n-1){
		int u,v,w;
		cin>>u>>v>>w;
		h[u].push_back({v,w});
		h[v].push_back({u,w});
	}
	d[0]=INF;
	fo(i,1,n)cin>>is[i];
	dfs(1,1);
	c[++cnt]=10*INF;
	sort(c+1,c+1+cnt);
	cnt=unique(c+1,c+1+cnt)-c-1;
	fo(i,1,cnt+1)t[i]=INF;
	ans[1]=1;
	ans[0]=d[0]=INF;
	dfs1(1,1);
	fo(i,2,n){
		if(ans[i]==INF){
			cout<<"-1 ";
		}else{
			cout<<ans[i]-1<<' ';
		}
	}
	return 0;
}
```
