注意到我们本质上是要在知道我们当前有哪些钥匙，有哪些箱子的情况下判断是否有解，构造最小化方案只需要我们枚举当前开哪个箱子后判断剩下箱子是否有解即可。

考虑你最开始有一把钥匙，每个箱子内恰好有一把钥匙的情况。

把钥匙的种类视作点，一个箱子视作开箱子类型钥匙和打开后获得钥匙之间的边，题意就变成了指定点出发欧拉路径。

但是如果一个箱子里有多把钥匙，问题就不是欧拉路了，考虑寻找一个图有解的情况：

- 当每类钥匙的总数大于等于需要使用的数量，且可以获取需要用的每种钥匙（上图从最开始拥有钥匙对应节点 BFS 可达），我们声称这是必然有解的。

必要性是显然的，充分性就是我们要说明始终存在一个可以打开的箱子，打开后不影响连通性。

你当前图满足：

对于任意需要的钥匙类型 $s$，存在一个钥匙种类序列 $k_1,k_2,...,k_m$，其中 $k_1$ 为你当前手上拥有的钥匙，$k_m=s$，$k_{i+1}$ 可以通过 $k_i$ 打开的箱子获得。

考虑你手上的某种钥匙 $a$，如果你当前拥有数量已经超过需要数量了，显然无影响，否则：

你现在有一个序列 $ka_1,ka_2,...,ka_{m_a}$ 可以获取一个 $a$，我们钦定 $\forall 1<i<m_a,ka_i\neq a$。

- 若 $ka_1\neq a$，则有：

  对于需要的 $\forall c$ 钥匙，你现在有一个钥匙种类序列 $kc_1,kc_2...,kc_{m_c}=c$ 可以获取 $c$，如果序列 $kc$ 中没有 $a$，$a$ 使用后不影响连通性，否则你考虑找到 $j$ 最大的 $kc_j$ 使得 $\exists i,ka_i=kc_j$，若你使用了 $a$，你现在可以使用 $ka_1,ka_2,...,ka_{i-1},kc_j,kc_{j+1},...,kc_{m_c}$ 获取 $c$。

- 若 $ka_1=a$，则有：

  直接用 $a$ 获取 $ka_2$，你发现 $ka_1\neq a$ 论证仍然成立。

故上述条件充分。

做就直接枚举当前位开哪个箱子，去掉这个箱子后在剩余图上 BFS 即可，时间复杂度 $O(tn^2k)$。

代码：

```cpp
#include<bits/stdc++.h> 
#define ll long long
using namespace std;
const int MAXN=200;
ll t;
ll k,n;
ll kv[205],cot[205],sum[205];
bool use[205],vis[205];
struct px
{
	ll nd;
	vector<ll>h;
}a[205];
struct ed
{
	ll v,next;
}edge[605];
ll head[205],cnt;
void add(ll u,ll v)
{
	edge[++cnt].v=v;edge[cnt].next=head[u];head[u]=cnt;
}
bool check()
{
	memset(head,0,sizeof(head));cnt=0;
	for(ll i=1;i<=MAXN;++i)
		if(kv[i])
		add(0,i);
	memset(vis,0,sizeof(vis));
	ll ns=0;
	for(ll i=1;i<=n;++i)
		if(!use[i])
			for(auto v:a[i].h)
				add(a[i].nd,v);	
	queue<ll>k;
	k.emplace(0);vis[0]=1;
	while(!k.empty())
	{
		ll id=k.front();k.pop();
		for(ll i=head[id];i;i=edge[i].next)
		{
			ll v=edge[i].v;
			if(!vis[v])
			vis[v]=1,k.emplace(v);
		}
	}
	for(ll i=1;i<=MAXN;++i)
		if(cot[i]&&!vis[i])
		return 0;
	return 1;
}
int main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>t;
	for(ll sb=1;sb<=t;++sb)
	{
		memset(use,0,sizeof(use));
		memset(cot,0,sizeof(cot));
		memset(kv,0,sizeof(kv));
		memset(sum,0,sizeof(sum));
		cin>>k>>n;
		ll ls;
		while(k--)
		cin>>ls,++kv[ls],++sum[ls];
		for(ll i=1;i<=n;++i)
		{
			cin>>a[i].nd;
			++cot[a[i].nd];
			ll s,ls;
			cin>>s;
			a[i].h.clear();
			while(s--)cin>>ls,a[i].h.emplace_back(ls),++sum[ls];
		}
		bool ko=0;
		for(ll i=1;i<=MAXN;++i)
			if(cot[i]>sum[i])
			{
				ko=1;break;
			}
		cout<<"Case #"<<sb<<": ";
		if(ko)
		{
			cout<<"IMPOSSIBLE\n";continue;
		}
		vector<ll>res;
		for(ll sb=1;sb<=n;++sb)
		{
			bool ok=0;
			for(ll i=1;i<=n;++i)
			{
				if(!use[i]&&kv[a[i].nd])
				{
					--kv[a[i].nd];use[i]=1;
					for(auto it:a[i].h)++kv[it];
					--cot[a[i].nd];
					if(check())
					{
						res.emplace_back(i);
						ok=1;
						break;
					}
					++cot[a[i].nd];
					use[i]=0;
					for(auto it:a[i].h)--kv[it];
					++kv[a[i].nd];
				}
			}
			if(!ok)
			{
				ko=1;break;
			}
		}
		if(ko)
		{
			cout<<"IMPOSSIBLE\n";continue;
		}
		for(auto it:res)cout<<it<<' ';
		cout<<'\n';
	}
}
```
