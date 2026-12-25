关于此题长链剖分优化 dp 的详细讲解。

题解区中已有一篇长链剖分优化 dp 的文章，但并没有给出详细的说明。

# 前置知识
1. 长链剖分。
# 算法详解
## 状态设计
记 $f_{x,l,c}$ 为在节点 x 的子树中，离 x 的距离至少为 l，开头为 c 的最长不降子序列。
## 状态转移
转移方程显然，考虑使用长链剖分优化转移，每次从长儿子复制状态，再与其他儿子暴力合并，由于每个点至多被暴力合并一次，所以复杂度 $\operatorname{O}(n\Sigma)$。
## 答案输出
最后答案为 $\max^z_{i-a}f_{x,p_x,c}+[c \le co_x]$。
# 代码
代码还挺好写的。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=2e5+5;
struct Node{
	int a[26];
	void build(int x)
	{
		for(int i=0;i<=25;i++)
			if(i!=x)
				a[i]=0;
			else
				a[i]=1;
	}
};
vector<Node>f[maxn];
int pc[maxn],n,p[maxn],len[maxn],c[maxn],ans[maxn];
vector<int>vt[maxn];
void dfs(int x,int fa)
{
	len[x]=1;
	for(int v:vt[x])
		if(v!=fa)
		{
			dfs(v,x);
			if(len[v]+1>len[x])
			{
				pc[x]=v;
				len[x]=len[v]+1;
			}
		}
}
void query(int x,int fa)
{
	if(pc[x])
	{
		query(pc[x],x);
		swap(f[pc[x]],f[x]);
		Node t;
		t.build(-1);
		f[x].push_back(t);
	}
	if(!pc[x])
	{
		Node t;
		t.build(c[x]);
		f[x].push_back(t); 
	}
	for(int v:vt[x])
	{
		if(v!=fa&&v!=pc[x])
		{
			query(v,x);
			for(int i=0;i<f[v].size();i++)
				for(int j=0;j<=25;j++)
					f[x][f[x].size()-((f[v].size()-i)+1)].a[j]=max(f[x][f[x].size()-((f[v].size()-i)+1)].a[j],f[v][i].a[j]);
		}
	}
	if(pc[x])
	{
		for(int i=0;i<=25;i++)
		{
			f[x][f[x].size()-1].a[i]=f[x][f[x].size()-2].a[i];	
			if(i>=c[x])
				f[x][f[x].size()-1].a[c[x]]=max(f[x][f[x].size()-1].a[c[x]],f[x][f[x].size()-2].a[i]+1);
		}
	}
	if((int)f[x].size()-p[x]-1>=0)
	{
		int t=0;
		for(int i=0;i<=25;i++)
			t=max(t,f[x][f[x].size()-p[x]-1].a[i]+bool(i>=c[x]));
		ans[x]=t;
	}else
		ans[x]=1;
}
int main()
{
	cin>>n;
	for(int i=1;i<=n;i++)
		cin>>p[i];
	for(int i=1;i<=n;i++)
	{
		char t;
		cin>>t;
		c[i]=t-'a';
	}
	for(int i=1;i<n;i++)
	{
		int u,v;
		cin>>u>>v;
		vt[u].push_back(v);
		vt[v].push_back(u);
	}
	dfs(1,0);
	query(1,0);
	for(int i=1;i<=n;i++)
		cout<<ans[i]<<"\n";
}
```
