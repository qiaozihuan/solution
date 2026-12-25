### 题目大意
一棵树，求解最大边权减去路径长度的差大于等于 $k$，即 $(w−l≥k)$ 的有序点对数量。

### 分析
求解路径问题，很容易想到点分治，通过枚举每一个分治点作为最近公共祖先，求跨分治点路径数，再通过容斥求解答案。
模版不会的，出门右转。  
[P3806 【模板】点分治](https://www.luogu.com.cn/problem/P3806)
### 思路
题目中要求的最大羊肉量，便是在每次递归时维护路径上边权的最大值。  

对于最短路径，由于在树上点与点只有唯一路径，所以便是每条路径不回头。 

##### 满足条件的点对数量便是求解：
1. 累加分治点到子树点点对数量。
2. 累加子树点跨分治点到子树点点对数量。
3. 减去同一子树中点对的贡献。


分析这个公式 $w−l≥k$ 可以转化为 $w−k≥l$。
这里 $l$ 为路径长度和。

先考虑不跨分治点，也就是端点为分治点的情况。可以通过直接递归，求得每个点对应的 $w$ 和 $l$，判断是否满足条件。

然后考虑跨分治点点对，对于当前子树中递归得到的 $w$ 和 $l$ 信息，大的 $w$ 才会产生影响，所以我们应该从小到大考虑 $w$，
考虑将所有得出的 $w$ 信息按升序排序，也就是所有子树链中，先加入 $w$ 小的链。后续 $w$ 大的链便可以直接使用递归得到的值。

再考虑满足条件的 $l$ 信息，因为长度和要满足$w-k≥l_1+l_2$，$l_1$ 为当前一条子链的长度，$l_2$ 为先前的子链的长度。  
也就是找满足 $w-k-l_1≥l_2$ 
的 $l_2$ 数量。  
这里可以用树状数组维护长度，
注意树状数组无法维护 $0$ 下标，所以在考虑时单独判断分治点，不能混在一起。

### 总结
对于每个分治点，递归每个子树，维护路径长度信息和路径最大值。每次加入一条新的链，查找已加入链中有没有符合条件，最后减去同一子树中不合法贡献。
最后有序点对，不要忘记乘二。  
最后就可以拿捏这道淀粉质。
### 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
struct aa
{
	int v,next,w;
}edge[200005];
int head[100005];
int cnt=0;
void add(int u,int v,int w)
{
	edge[++cnt].v=v;
	edge[cnt].w=w;
	edge[cnt].next=head[u];
	head[u]=cnt;
}
int size[100005];
bool vis[100005];
void getsize(int u,int fat)
{
	size[u]=1;
	for(int i=head[u];i;i=edge[i].next)
	{
		int v=edge[i].v;
		if(v!=fat&&!vis[v])
		{
			getsize(v,u);
			size[u]+=size[v];
		}
	}
}
int getrt(int u,int fat)
{
	getsize(u,fat);
	int half=size[u]/2;
	bool be=0;
	while(!be)
	{
		be=1;
		for(int i=head[u];i;i=edge[i].next)
		{
			int v=edge[i].v;
			if(v!=fat&&!vis[v]&&size[v]>half)
			{
				fat=u;
				u=v;
				be=0;
				break;
			}
		}
	}
	return u;
}
int n,k;
int tree[100005];
void change(int u,int v)
{
	for(int i=u;i<=100005;i+=i&(-i))
	{
		tree[i]+=v;
	}
}
int query(int u)
{
	int ans=0;
	for(int i=u;i;i-=i&(-i))
	{
		ans+=tree[i];
	}
	return ans;
}
int ans=0;
struct bb
{
	int len,w;
};
bb stk[100005];int stkcnt=0;
void dfs(int u,int fat,int deep,int k)
{
	if(!vis[u]) stk[++stkcnt]={deep,k};	
	for(int i=head[u];i;i=edge[i].next)
	{
		int v=edge[i].v;
		if(v==fat||vis[v]) continue;
		dfs(v,u,deep+1,max(k,edge[i].w));
	}
}
bool cmp(bb a,bb b)
{
	return a.w<b.w;
}
void calc(int u)
{
	stkcnt=0;
	dfs(u,0,0,0);
	sort(stk+1,stk+stkcnt+1,cmp);
	for(int i=1;i<=stkcnt;i++)
	{
		int len=stk[i].len;
		int w=stk[i].w;
		if(w-len-k>=0) ans++;
		ans+=query(max(0ll,w-len-k));
		change(len,1);
	}
	for(int i=1;i<=stkcnt;i++)
	{
		change(stk[i].len,-1);
	}
	for(int i=head[u];i;i=edge[i].next)
	{
		int v=edge[i].v;
		if(!vis[v])
		{
			stkcnt=0;
			dfs(v,u,1,edge[i].w);
			sort(stk+1,stk+stkcnt+1,cmp);
			for(int j=1;j<=stkcnt;j++)
			{
				int len=stk[j].len;
				int w=stk[j].w;
				ans-=query(max(0ll,w-len-k));
				change(len,1);
			}
			for(int j=1;j<=stkcnt;j++)
			{
				change(stk[j].len,-1);
			}
		}
	}
}
void solve(int u)
{
	vis[u]=1;
	calc(u);
	for(int i=head[u];i;i=edge[i].next)
	{
		int v=edge[i].v;
		if(!vis[v])
		{
			solve(getrt(v,u));
		}
	}
}
signed main()
{
	cin>>n>>k;
	for(int i=1;i<n;i++)
	{
		int u,v,w;
		cin>>u>>v>>w;
		add(u,v,w);
		add(v,u,w);
	}
	solve(getrt(1,0));
	cout<<(ans<<1);//有序点对*2。
}
```

[双倍经验](https://www.luogu.com.cn/problem/P5351)  
---
### ✿✿ヽ(°▽°)ノ✿完结撒花✿✿ヽ(°▽°)ノ✿
