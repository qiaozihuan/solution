# 题解：P11102 \[ROI 2022] 搬货 (Day 2)

[题目链接](https://www.luogu.com.cn/problem/P11102)

:::info[本题解有极速版]
题意：

> 初始在点 $1$ 求到所有点 $i(2\leq i \leq n)$ 的长度为偶数且对于路径上经过的第 $2k$ 条边都满足这条边和第 $2k-1$ 条边属于同一点双。

边双缩点后标记每条边属于的点双，设 $ans_{i,j}$ 和 $anso_i$ 表示目前经过奇数条边上一个经过的边属于点双 $j$ 和目前经过偶数条边时从点 $1$ 到点 $i$ 的最短路。直接 $bfs$ 即可，答案即为 $anso_i$。
:::

题意简述：有一个叉车带着货停在节点 $1$，当它带着货时可以耗费 1 时间将货卸在相邻节点并堵塞该点；不带着货时可以耗费 1 时间将相邻节点的货吸到叉车所在点，或不耗费时间将叉车移动到一个相邻的点。求对每个 $i(2\leq i \leq n)$ 叉车带着货到达该点至少需要多少时间。

明显最短路，设 $ans_{i,0/1}$ 表示货在点 $i$ 时最短时间是奇数或偶数时的最小值，因为每次卸货或吸货都花费 1 时间且货下次移动不可用同样方式，叉车和货在一起时耗费时间一定是偶数，分离时一定为奇数，所以答案即为 $ans_{i,0}$。

考虑无视题目给的限制直接做分层图最短路，发现样例都过不了。分析原因。

![](https://cdn.luogu.com.cn/upload/image_hosting/po8zjfbu.png)

例如在此样例中，点 $1$ 直接到点 $5$ 最短路为 $1 \to 3 \to 5$，但实际上点 $1$ 的叉车将货放至点 $3$ 后该点被货堵塞，叉车到不了点 $5$。由此可知叉车和货在一起的点必须和上一次在一起的点在同一个点双。一个点可能属于多个点双，但一条边只属于一个点双，方便起见，后文主要讨论边。

考虑改写 $ans$ 定义，$ans_{i,0}$ 意义不变，$ans_{i,k}(k>0)$ 表示车货分离时经属于编号为 $k$ 的点双来到 $i$ 点，因此下次转移时经过的边也必须是属于编号为 $k$ 的点双。

然后就可以直接 bfs 求最短路了，具体实现见代码。

```cpp
#include<iostream>
#include<algorithm>
#include<vector>
#include<stack>
#include<queue>
using namespace std;
struct daan{
	long long v,bh;//边的终点和编号 
};
long long T,n,m,bh,bhp,dfn[500001],low[500001],ebh[500001]/*边属于的点双的编号*/,anso[500001];//答案 
vector<daan>v[500001];
vector<int>ans[500001];//长度为奇数时的最短路，第二维表示上一个经过的边是v[i][j].bh，用unordered_map等存会MLE 
stack<int>st;
queue<int>q,bel;
bool cmp(daan j,daan k)//按边属于的点双编号大小排序 
{
	if(ebh[j.bh]==ebh[k.bh])
	  return j.v<k.v;
	return ebh[j.bh]<ebh[k.bh];
}
void dfs(long long x,long long fa)//点双缩点 
{
	bh++;
	dfn[x]=low[x]=bh;
	for(int z=0;z<v[x].size();z++)
	{
		if(v[x][z].v==fa)
		{
			fa=0;
			continue;
		}
		if(dfn[v[x][z].v]==0)//与普通点双类似 
		{
			st.emplace(v[x][z].bh);
			dfs(v[x][z].v,x);
			if(low[v[x][z].v]>=dfn[x])
			{
				bhp++;
				while(st.top()!=v[x][z].bh)
				{
					ebh[st.top()]=bhp;
					st.pop();
				}
				ebh[st.top()]=bhp;
				st.pop();
			}
			else
			  low[x]=min(low[x],low[v[x][z].v]);
		}
		else if(dfn[x]>dfn[v[x][z].v])
		{
			st.emplace(v[x][z].bh);
			low[x]=min(low[x],dfn[v[x][z].v]);
		}
	}
}
void bfs()//广搜 
{
	for(int z=1;z<=n;z++)
	  anso[z]=-1; 
	anso[1]=0;
	q.emplace(1);
	bel.emplace(0);
	while(!q.empty())
	{
		long long x=q.front(),belo=bel.front();
		q.pop();
		bel.pop();
		if(belo==0)//长度为偶数 
		{
			for(int z=0;z<v[x].size();z++)
			{
				long long jkl=lower_bound(v[v[x][z].v].begin(),v[v[x][z].v].end(),(daan){-1,v[x][z].bh},cmp)-v[v[x][z].v].begin();
				if(ans[v[x][z].v][jkl]==-1)
				{
					ans[v[x][z].v][jkl]=anso[x]+1;
					q.emplace(v[x][z].v);
					bel.emplace(jkl+1);
				}
			}
		}
		else//为奇数 
		{
			belo--;
			for(int z=lower_bound(v[x].begin(),v[x].end(),(daan){-1,v[x][belo].bh},cmp)-v[x].begin();z<upper_bound(v[x].begin(),v[x].end(),(daan){11415141ll,v[x][belo].bh},cmp)-v[x].begin();z++)//筛选出满足条件边再枚举，直接枚举会TLE 
			{
				if(anso[v[x][z].v]==-1)
				{
					anso[v[x][z].v]=ans[x][belo]+1;
					q.emplace(v[x][z].v);
					bel.emplace(0);
				}
			}
		}
	}
}
void work()
{
	cin>>n>>m;
	for(int z=1;z<=n;z++)//初始化 
	{
		ans[z].clear();
		dfn[z]=low[z]=0;
		ebh[z]=0;
		v[z].clear();
	}
	for(int z=1;z<=m;z++)
	{
		long long j,k;
		cin>>j>>k;
		v[j].emplace_back((daan){k,z});
		v[k].emplace_back((daan){j,z});
		ans[j].emplace_back(-1);//初始化ans 
		ans[k].emplace_back(-1);
	}
	dfs(1,0);
	for(int z=1;z<=n;z++)
	  sort(v[z].begin(),v[z].end(),cmp);//排序，方便bfs中筛选满足条件的边 
	bfs();
	for(int z=2;z<=n;z++)
	  cout<<anso[z]<<" ";
	cout<<"\n";
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>T;
	for(int z=1;z<=T;z++)
	  work();
	return 0;
}
```
