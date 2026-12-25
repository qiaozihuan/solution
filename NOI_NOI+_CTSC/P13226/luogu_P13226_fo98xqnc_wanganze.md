### 题意
已知一些英语单词和法语单词，还有一些未知语言的句子，英语句子里的一定是英语单词，法语句子里的一定是法语单词。问英语法语单词的最小交集。

### 分析
考虑最小割。

给每个单词分成入点和出点 $s_i$ 和 $t_i$，两者连流量为 $1$ 的边。割掉这条边意味着认定这个单词是双语的。

每个句子也分成入点 $u_i$ 和出点 $v_i$。那么我们所求的就是 $u_1$ 到 $v_2$ 的最小割。

$u_i$ 向句子中的单词的入点连边，单词的出点向 $v_i$ 连边，流量均为 $\infin$，不可割掉，表示单词和句子的语言一致。$v_i$ 再和 $u_i$ 连一条流量 $\infin$ 的边，表示句子只能属于一个语言。

### 实现

可以使用 `stringstream` 读入（详见代码），也可以用 `getline` 的分隔符读入。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 5010;
typedef long long LL;
struct edge
{
	LL x,cap,rev;
};
vector<edge> e[N];
int n,m,s,t;
int d[N],it[N];
void add(int a,int b,LL c)
{
	e[a].push_back({b,c,(LL)e[b].size()});
	e[b].push_back({a,0,(LL)e[a].size() - 1});
}
void bfs()
{
	memset(d,-1,sizeof d);
	queue<int> q;
	d[s] = 0;
	q.push(s);
	while(!q.empty())
	{
		int u = q.front();
		q.pop();
		for(auto t : e[u])
			if(t.cap > 0 && d[t.x] < 0) d[t.x] = d[u] + 1,q.push(t.x);
	}
}
LL dfs(int u,LL f)
{
	if(u == t) return f;
	for(int &i = it[u]; i < e[u].size(); i ++)
	{
		edge &t = e[u][i]; 
		if(d[u] < d[t.x] && t.cap > 0)
		{
			LL d = dfs(t.x,min(f,t.cap));
			if(d > 0)
			{
				t.cap -= d;
				e[t.x][t.rev].cap += d;
				return d;
			}
		}
	}
	return 0;
}
LL dinic() 
{
	LL flow = 0;
	while(1)
	{
		bfs();
		if(d[t] < 0) break;
		memset(it,0,sizeof it);
		LL d = dfs(s,1e18);
		while(d > 0)
		{
			flow += d;
			d = dfs(s,1e18);
		}
	}
	return flow;
}
unordered_map<string,int> mp;
int idx;
int main()
{
	int tt;
	cin>>tt;
	for(int id = 1; id <= tt; id ++)
	{
		cin>>n;
		s = 1,t = 4;
		idx = 2 * n;
		for(int i = 1; i <= n; i ++)
		{
			string str;
			while(str == "") getline(cin,str);
			stringstream ss;
			ss<<str;
			int u = 2 * i - 1,v = 2 * i;
			add(v,u,1e9);
			while(ss>>str)
			{
				if(!mp[str]) mp[str] = idx + 2,idx += 2,add(mp[str],mp[str] + 1,1);
				add(u,mp[str],1e9);
				add(mp[str] + 1,v,1e9);
			}
		}
		printf("Case #%d: %lld\n",id,dinic());
		mp.clear();
		for(int i = 0; i <= idx + 1; i ++) e[i].clear();
	}
	return 0;
}

```
