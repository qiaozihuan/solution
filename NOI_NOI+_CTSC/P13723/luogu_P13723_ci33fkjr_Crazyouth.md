## 分析

我们考虑这样一个算法：

对所有大学名称建立 AC 自动机，但是每一个状态（即结点）上面存一个长度为 $m$ 的数组。对于每一条边 $i$，设它连接 $u,v$，那么就在串 $u$ 对应的状态上的数组第 $i$ 位加一，$v$ 的第 $i$ 位减一，这样一个连通块出现次数相等就等价于在处理询问的时候访问到的状态上的数组的每一位之和都是 $0$。

不难发现这个做法复杂度 $O(m\sum|t|)$，过不了。但是有一种东西叫做和哈希，就是在星战用到的那个算法。我们为每一个下标 $i$ 赋一个随机权值 $r_i$，在该下标加一时改为加 $r_i$，减法同理。那么数组全 $0$ 就等价于这所有哈希值和为 $0$，冲突概率是很小的。

复杂度 $O(m+\sum|t|)$。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
string s;
int r[1000010],pos[1000010];
struct node
{
	int son[27];
	unsigned long long hs;
	int fail;
	int idx;
	node()
	{
		memset(son,0,sizeof son);
		hs=fail=idx=0;
	}
}tr[1000010];
int tot=0,icnt=0;
unsigned long long ans=0;
void insert(int idx)
{
	int u=0;
	for(int i=0;i<s.size();i++)
	{
		int &nxt=tr[u].son[s[i]&31];
		if(!nxt) nxt=++tot;
		u=nxt;
	}
	pos[idx]=u;
}
void build()
{
	queue<int> q;
	for(int i=0;i<27;i++) if(tr[0].son[i]) q.push(tr[0].son[i]);
	while(q.size())
	{
		int u=q.front();
		q.pop();
		for(int i=0;i<27;i++)
		{
			if(tr[u].son[i])
			{
				tr[tr[u].son[i]].fail=tr[tr[u].fail].son[i];
				tr[tr[u].son[i]].hs+=tr[tr[tr[u].fail].son[i]].hs;
				q.push(tr[u].son[i]);
			}
			else tr[u].son[i]=tr[tr[u].fail].son[i];
		}
	}
}
void query()
{
	int u=0;
	for(int i=0;i<s.size();i++)
	{
		u=tr[u].son[s[i]&31];
		ans+=tr[u].hs; 
	}
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	mt19937_64 rnd(19260817);
	int n,m,k;
	cin>>n>>m>>k;
	getline(cin,s);
	for(int i=1;i<=n;i++)
	{
		getline(cin,s);
		insert(i);
	}
	for(int i=1;i<=m;i++)
	{
		r[i]=rnd();
		int u,v;
		cin>>u>>v;
		tr[pos[u]].hs+=r[i];
		tr[pos[v]].hs-=r[i];
	}
	build();
	getline(cin,s);
	while(k--)
	{
		getline(cin,s);
		ans=0;
		query();
		cout<<(ans?"no":"yes")<<'\n';
	}
}
