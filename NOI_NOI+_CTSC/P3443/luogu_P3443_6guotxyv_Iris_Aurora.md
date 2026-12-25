> 给定 $n$ 个点 $m$ 条边的有向图，保证没有重边。
>
> 你需要找一个从 $1$ 开始到 $1$ 结束的欧拉回路（每条边恰好经过一次），
>
> 满足 $t$ 个限制形如 $x_1,x_2,\cdots,x_k$ 必须在回路中连续经过。
>
> 求能否找到满足条件的回路，若可以输出一条满足条件的回路。
>
> $2\le n\le 5\times 10^4,1\le m\le 2\times 10^5,0\le t\le 10^4,2\le k\le 2\times 10^5$。

首先发现每个限制会提供 $k-1$ 个形如 $(x_1,x_2)$ 这条边必须恰好在 $(x_2,x_3)$ 这条边前经过的条件，将其视为一条约束边 $(x_1,x_2)\to (x_2,x_3)$。

于是这些约束边会形成一些链，如果出现环/分叉那么不合法。

判掉这个之后，我们不把链中的边加入图，而是把这些链直接看作从链头指向链尾的边，

求有向图欧拉回路即可，最后输出答案时再展开。

时间复杂度 $\mathcal{O}(n+m+\sum k)$。

另：这题数据实际的 $k$ 的范围貌似是 $2\times 10^5$，原题面也是这个，导致我 RE 96pts 了很久。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define PII pair<int,int>
using namespace std;
const int MAXN = 5e4 + 10;
const int MAXK = 2e5 + 10;
const int MAXM = 2e5 + 10;

int n,m,T,num=0,tot=0;
int t[MAXK];
PII e[MAXM];
unordered_map<int,int>eid[MAXN],exi[MAXM];
vector<int>E[MAXM],Q[MAXM],Ans;
vector<PII>G[MAXN];
int deg[MAXM],I[MAXN],O[MAXN];
int st[MAXM],top=0;
bool us[MAXM];

void dfs(int u){
	while(!G[u].empty()){
		int v=G[u].back().first,id=G[u].back().second;
		G[u].pop_back();
		dfs(v),st[++top]=id;
	}
}

int main(){
	freopen("postman.in","r",stdin);
	freopen("postman.out","w",stdout);
	scanf("%d%d",&n,&m);
	FL(i,1,m)
		scanf("%d%d",&e[i].first,&e[i].second),eid[e[i].first][e[i].second]=i;
	scanf("%d",&T);
	FL(i,1,T){
		int K,u=0;
		scanf("%d",&K);
		FL(j,1,K){
			scanf("%d",&t[j]);
			if(j>1){
				if(!eid[t[j-1]][t[j]]) puts("NIE"),exit(0);
				if(u){
					int v=eid[t[j-1]][t[j]];
					if(!exi[u][v]) exi[u][v]=1,E[u].push_back(v),deg[v]++;
					u=v;
				}
				else u=eid[t[j-1]][t[j]];
			}
		}
	}
	FL(i,1,m) if((int)E[i].size()>=2||deg[i]>=2) puts("NIE"),exit(0);
	FL(i,1,m){
		if(us[i]||deg[i]||E[i].empty()) continue;
		us[i]=1,Q[++num].push_back(i);
		int j=i;
		while(!E[j].empty())
			j=E[j][0],deg[j]--,us[j]=1,Q[num].push_back(j);
		G[e[i].first].push_back({e[j].second,num+m}),tot++,O[e[i].first]++,I[e[j].second]++;
	}
	FL(i,1,m) 
		if(!us[i]){
			if(deg[i]||!E[i].empty()) puts("NIE"),exit(0);
			G[e[i].first].push_back({e[i].second,i}),tot++,O[e[i].first]++,I[e[i].second]++;
		}
	FL(i,1,n) if(I[i]!=O[i]) puts("NIE"),exit(0);
	dfs(1);
	if(top!=tot) puts("NIE"),exit(0);
	puts("TAK");
	FR(i,top,1){
		if(st[i]<=m) Ans.push_back(st[i]);
		else for(int j:Q[st[i]-m]) Ans.push_back(j);
	}
	if(Ans.empty()||e[Ans[0]].first!=1||e[Ans.back()].second!=1) puts("NIE"),exit(0); 
	for(int i:Ans) printf("%d\n",e[i].first);
	printf("%d\n",e[Ans.back()].second);
}
```
