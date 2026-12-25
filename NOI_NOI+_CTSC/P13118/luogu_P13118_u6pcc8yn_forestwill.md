# 题解 P13118 \[\[GCJ 2019 #2] Contransmutation]

[题目链接](https://www.luogu.com.cn/problem/P13118)

题意简述：你有 $n$ 种金属，对于每个金属 $i$ 可以选择将 1 克该金属转化成 1 克 $R_{i,1}$ 和 1 克 $R_{i,2}$ 金属。初始对于每种金属 $i$ 你有 $G_i$ 克。求金属 $1$ 的数量最多可以达到多少克或报告无上限。

进行图论建模，将转化关系视为点 $i$ 向 $R_{i,1}$，$R_{i,2}$ 分别连单向边。然后进行缩点，因为一个强连通分量的金属可以实现相互转化，可以当成一个金属处理。可以发现，一种金属转化成金属 $1$ 的最多数量不会因其他金属的多或少而改变。那设 $sum_i$ 表示强连通分量 $i$ 中种类的 1 克金属最多可以转化成金属 $1$ 的数量，容易得出转移：

$$
sum_i=sum_{R_{i,1}}+sum_{R_{i,2}}
$$

转移顺序即为拓扑序。

但到这里还没有结束，因为题目可能出现像第一组样例一样的永动机情况，这时 $sum$ 数组就废了，需要另外考虑。

可以发现，一种非 $1$ 金属可以进行无限次转化的同时自身的质量不减少或 $1$ 金属可以产生无限个 $1$ 金属就是永动机。

映射到图上，只需要满足以下条件中的一个即为永动机。

- 一个不包含 $1$ 金属的大小大于 1 的强连通分量（其中金属的至少一种产物可以转化成自己）。
- 一个不包含 $1$ 金属的大小为 1 的强连通分量的至少一种产物是自己。
- 一个包含 $1$ 金属的强连通分量存在一个点它的两个产物都是该强连通分量的（即可以用一个自己造出两个自己）。

考虑什么永动机对答案有影响。可以发现如果一个永动机的产物可以经过转化生成金属 $1$，那金属 $1$ 就无上限，否则就对金属 $1$ 无影响。

用 $tag_i$ 表示强连通分量 $i$ 是否满足是永动机或可以让金属 $1$ 数量无上限这两个条件的一种，用 $is1_i$ 表示强连通分量 $i$ 中的金属是否可以经过若干次转化成为金属 $1$。根据上述思路，转移即为：

$$
is1_i = is1_{R_{i,0}} \lor is1_{R_{i,1}}
$$

$$
tag_i = 
\begin{cases}
\text{true}, & (tag_{R_{i,1}} \land is1_{R_{i,1}}) \lor (tag_{R_{i,2}} \land is1_{R_{i,2}}) \lor \text{isl}_i \\
\text{false}, & \text{otherwise}
\end{cases}
$$

对于每个不为 $0$ 的 $G_i$ 如果它不会让金属 $1$ 数量无限就判定无上限，否则就对答案产生 $G_i \times sum_i$ 的贡献。

代码如下：

```cpp
#include<iostream>
#include<vector>
#include<stack>
using namespace std;
const long long mod=1e9+7;
long long T,n,ans,bh,bhp,dfn[100001],low[100001],belong[100001],sum1[100001];
vector<int>v[100001],bigpoint[100001];
bool instack[100001],tag[100001],is1[100001],vis[100001];
stack<int>st;
void dfs(long long x)//缩点板子
{
	bh++;
	dfn[x]=low[x]=bh;
	st.push(x);
	instack[x]=true;
	for(int z=0;z<v[x].size();z++)
	{
		if(dfn[v[x][z]]==0)
		{
			dfs(v[x][z]);
			low[x]=min(low[x],low[v[x][z]]);
		}
		else if(instack[v[x][z]]==true)
		  low[x]=min(low[x],dfn[v[x][z]]);
	}
	if(low[x]==dfn[x])
	{
		bhp++;
		is1[bhp]=vis[bhp]=false;
		sum1[bhp]=0;
		bigpoint[bhp].clear();
		while(st.top()!=x)
		{
			belong[st.top()]=bhp;
			instack[st.top()]=false;
			bigpoint[bhp].push_back(st.top());
			st.pop();
		}
		belong[x]=bhp;
		instack[x]=false;
		bigpoint[bhp].push_back(x);
		st.pop();
	}
}
void topdfs(long long x)//这里偷懒用了记忆化搜索，但效果和拓扑排序是一样的
{
	if(vis[x]==true)
	  return;
	vis[x]=true;
	for(int z=0;z<bigpoint[x].size();z++)
	{
		long long tow=belong[v[bigpoint[x][z]][0]];
		if(tow!=x)//防止sum1自己加自己
		{
			topdfs(tow);
			is1[x]=(is1[x]|is1[tow]);//转移
			if(is1[tow]==true)
			  tag[x]=(tag[x]|tag[tow]);
			if(tag[tow]==false)
			  sum1[x]=(sum1[x]+sum1[tow])%mod;
		}
		tow=belong[v[bigpoint[x][z]][1]];
		if(tow!=x)//和上面一样
		{
			topdfs(tow);
			is1[x]=(is1[x]|is1[tow]);
			if(is1[tow]==true)
			  tag[x]=(tag[x]|tag[tow]);
			if(tag[tow]==false)
			  sum1[x]=(sum1[x]+sum1[tow])%mod;
		}
	}
}
void work(long long nt)
{
	ans=bh=bhp=0;
	cin>>n;
	for(int z=1;z<=n;z++)
	{
		v[z].clear();//清空上一组数据的残留
		long long j,k;
		cin>>j>>k;
		v[z].push_back(j);//建图
		v[z].push_back(k);
		dfn[z]=0;//初始化
	}
	for(int z=1;z<=n;z++)
	  if(dfn[z]==0)
		dfs(z);
	for(int z=1;z<=bhp;z++)
	{
		tag[z]=false;//初始化
		for(int y=0;y<bigpoint[z].size();y++)
		{
			long long tow=bigpoint[z][y];
			if((z==belong[1]&&belong[v[tow][0]]==z&&belong[v[tow][1]]==z)||(bigpoint[z].size()>1&&z!=belong[1])||(bigpoint[z].size()==1&&(v[tow][0]==tow||v[tow][1]==tow)&&z!=belong[1]))//判定永动机
			{
				tag[z]=true;
				break;
			}
		}
	}
	bool limitless=false;
	is1[belong[1]]=true;
	sum1[belong[1]]=1;
	vis[belong[1]]=true;
	for(int z=1;z<=n;z++)
	{
		long long jkl;
		cin>>jkl;
		if(jkl==0)
		  continue;
		topdfs(belong[z]);
		if(tag[belong[z]]==true&&is1[belong[z]]==true)
		  limitless=true;//判定无上限
		else
		  ans=(ans+jkl*sum1[belong[z]]%mod)%mod;//答案增加
	}
	cout<<"Case #"<<nt<<": ";//输出
	if(limitless==true)
	  cout<<"UNBOUNDED\n";
	else
	  cout<<ans<<"\n";
}
int main()
{
	cin>>T;
	for(int z=1;z<=T;z++)
	  work(z);
	return 0;
}
```
