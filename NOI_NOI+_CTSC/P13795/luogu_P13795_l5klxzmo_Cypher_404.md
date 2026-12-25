# 题解：P13795 [SWERC 2023] Flag performance

有点厉害的题。感谢某位不愿透露姓名的同学指导。

## 题意
给定 $n,k,T$。

随后依次给出 $T$ 个长度为 $n$ 排列 $p$。你需要求出**恰好**经过 $k$ 次可以变成顺序排列的方案数 $\bmod\ 10^9+7$。
## 思路
首先第一步转化，将**多个**排列**转化为顺序排列**的问题变成：将**顺序排列**变成**每一个排列**的问题。

若是暴力跑出所有的排列，那么各方面肯定升天了。所以思考如何用别的状态代替全排列。

那么就很难想到用：[link](https://www.luogu.com.cn/problem/P2404)。但不难发现 $n$ 的拆分个数相对于全排列是极小的。

为什么能这样转化呢？将原排列的 $i\to p_i$ 建成一张图。那么就会变成一个拥有 $\le n$ 个环的无向图。

至于这又是为什么，感性理解吧。有时间可以去看看这个 [link](https://www.bilibili.com/video/BV15S4y1n7fb)。

那么现在就可以使用这一张图来代替原有的一堆全排列了。因为我们只在乎交换关系而不是数字大小。

再考虑如何得到方案数。此处要考虑完全，一种是一个大环分成两个小环，一种是两个小环合成一个大环。

至于为什么能够**分裂**和**合并**呢？

![](https://cdn.luogu.com.cn/upload/image_hosting/nvqemnci.png)

如果在同一个环上就可以将其分裂为两个环，反之，就可以合并成一个环。

最后预处理答案太简单了以至于不知道怎么形容。

求得答案时使用并查集维护集合数量即可。由于某一个排列并不好直接查询和判断，所以可以使用哈希的方式快速判断。

## Code
总觉得有地方没讲清楚，如果有改进建议或者问题可以评论或私信提出。

```c++
#include<bits/stdc++.h>
using namespace std;
const int N=6060;
int n,T;
const int mod=1000000007;
const unsigned long long base=131,add=29;
int p[35],fa[N],siz[N];
struct node//处理排列哈希（懒得康托展开了没必要）
{
	unsigned long long operator()(const vector<int> &a)const
	{
		unsigned long long ret=0;
		for(int i=0;i<a.size();i++)
		{
			ret*=base;
			ret+=a[i]+add;
		}
		return ret;
	}
};
unordered_map<vector<int>,int,node>vis;//存储哪一个拆分出现过，并存储其编号
int cnt;
long long f[N][N];
void dfs(vector<int> &nw)
{
	for(int i=0;i<nw.size();i++)
	{
		int sum=nw[i];
		for(int j=1;j<sum;j++)
		{
			if(j>sum-j) break;//去重
			vector<int> net=nw;
			net.erase(net.begin()+i);//将一个环拆成两个
			net.emplace_back(j);
			net.emplace_back(sum-j);
			sort(net.begin(),net.end());
			if(vis.find(net)==vis.end())
			{
				vis[net]=++cnt;
				dfs(net);
			}
			if(sum==j+j)//刚好是总环长一半时有两种分裂情况时相同的，要注意去重
				f[vis[nw]][vis[net]]+=j;
			else
				f[vis[nw]][vis[net]]+=sum;//不然就没有咯
		}
	}
	for(int i=0;i<nw.size();i++)
	{
		for(int j=i+1;j<nw.size();j++)
		{
			vector<int>net=nw;
			net.erase(net.begin()+j);
			net.erase(net.begin()+i);
			net.emplace_back(nw[i]+nw[j]);//合并！
			sort(net.begin(),net.end());
			if(vis.find(net)==vis.end())
			{
				vis[net]=++cnt;
				dfs(net);
			}
			f[vis[nw]][vis[net]]+=nw[i]*nw[j];//nw[]是某个集合的大小，所以是乘法
		}
	}
}
long long ans[N][1010];
struct edge
{
	int v,net;
	long long w;
}e[N*N];
int head[N],tot;
void addedge(int u,int v,long long w)
{
	tot++;
	e[tot].v=v;
	e[tot].w=w;
	e[tot].net=head[u];
	head[u]=tot;
}
int findfa(int u)
{
	return (fa[u]==u)?(u):(fa[u]=findfa(fa[u]));
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int k;
	cin>>n>>k>>T;
	vector<int>s;
	s.emplace_back(n);
	vis[s]=++cnt;
	dfs(s);
	for(int i=1;i<=cnt;i++)
	{
		for(int j=1;j<=cnt;j++)//双向哦
		{
			if(f[i][j])//可以转化就建边
			{
				addedge(i,j,f[i][j]);
			}
		}
	}
	s.clear();
	for(int i=1;i<=n;i++) s.emplace_back(1);
	ans[vis[s]][0]=1;//初始状态
	for(int i=1;i<=1000;i++)
	{
		for(int j=1;j<=cnt;j++)
		{
			for(int k=head[j];k;k=e[k].net)
			{
				ans[j][i]+=ans[e[k].v][i-1]*e[k].w;//从恰好 k-1 转化过来
				ans[j][i]%=mod;//取模
			}
		}
	}
	while(T--)
	{
		for(int i=1;i<=n;i++)
		{
			cin>>p[i];
		}
		s.clear();
		for(int i=1;i<=n;i++)
		{
			fa[i]=i;//初始化并查集
			siz[i]=1;
		}
		for(int i=1;i<=n;i++)
		{
			int fx=findfa(i);
			int fy=findfa(p[i]);
			if(fx==fy) continue;
			fa[fx]=fy;
			siz[fy]+=siz[fx];
		}
		for(int i=1;i<=n;i++)
		{
			if(findfa(i)==i)
			{
				s.emplace_back(siz[i]);
			}
		}
		sort(s.begin(),s.end());
		cout<<ans[vis[s]][k]<<'\n';
	}
    return 0;
}
```
已经尽量详细了喵。

感谢收看喵。
