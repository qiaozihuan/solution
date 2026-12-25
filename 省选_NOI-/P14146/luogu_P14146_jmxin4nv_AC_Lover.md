没有那么 Ad-hoc 的 Ad-hoc。

先考虑最简单的反转 $K_3$，我们发现这个操作不会改变这三个点的度数奇偶性，进一步地，$K_4$ 会把这四个点的度数奇偶性全部反转。我们可以推广到，反转 $K_x$ 时如果 $x$ 为奇数，则选择的所有点度数奇偶性不变，否则奇偶性将全部反转。

受部分分启发，我们先考虑 $G$ 中所有点度数为偶数的情况。由于 $K_3$ 的反转不会影响奇偶性，我们考虑只用 $K_3$ 来操作，这样可以一直维持状态（有点博弈论的思想？）。然后不难得到这样一个做法，我们先把 $1$ 剥离出来，即将 $1$ 的所有临点两两配对成 $(u_1,u_2)$，然后执行 $(1,u_1,u_2)$，不难发现这样可以将 $1$ 剥离成一个孤立点，同时由于我们只操作 $K_3$，其余点的度数奇偶性仍然维持为偶数。利用这个结构，我们考虑找到剩余图中的每条边 $(u,v)$，然后执行 $(1,u,v)$，由于每个点度数均为偶数，这样操作完所有的 $(1,u)$ 一定是被反转偶数次，因此图中所有边就被断开了。

进一步考虑一般的情况。我们尝试将图 $G$ 转化成所有点度数都是偶数的特殊形态。考虑度数为奇数的点集 $S$，则一定有 $|S|$ 为偶数（因为度数和一定为偶数）。由于 $K_4,K_6$ 等操作可以反转奇偶性，那我们用 $K_4,K_6$ 即可不重不漏地反转掉 $S$ 中的所有点：

- 若 $|S|\bmod 4=0$，那直接 $4$ 个一组执行 $K_4$ 即可。
- 若 $|S|\bmod 4=2\wedge |S|>2$，那么先用 $K_6$ 反转前 $6$ 个，然后就变成第一种情况，直接 $4$ 个一组做 $K_4$。
- 若 $|S|=2$，特殊情况，再拉 $4$ 个偶点 $T$ 来操作，对 $S\cup T$ 做 $K_6$，这样只剩下 $T$ 是奇数，再对 $T$ 做 $K_4$ 即可。

:::info[代码]
```cpp
#include <bits/stdc++.h>
#define psb push_back

using namespace std;

typedef long long ll;
const int N=100010;
int n, m;

ll get(int x,int y) { return 1ll*(x-1)*n+y; }
unordered_map<ll,int> mp;
int deg[N]; int odd[N],tot;

vector<vector<int> > ans;
void flip(vector<int> o)
{
	sort(o.begin(),o.end()); ans.psb(o);
	for (int i=0;i<o.size();i++)
		for (int j=i+1;j<o.size();j++)
			mp[get(o[i],o[j])]^=1;
}

vector<int> G[N];
void decode()
{
	for (int i=1;i<=n;i++) G[i].clear();
	for (auto [id,o] : mp)
	{
		if (!o) continue;
		int u=(id-1)/n+1, v=(id-1)%n+1;
		G[u].psb(v);
	}
}

void work()
{
	for (int i=1;i<=n;i++) if (deg[i]&1) odd[++tot]=i;
	auto fun = [&](int l,int r) {
		vector<int> op;
		for (int i=l;i<=r;i++) op.psb(odd[i]);
		return op;
	};
	if (!tot) return;
	if (tot%4==0)
	{
		for (int i=1;i<=tot;i+=4) 
			flip(fun(i,i+3));
	}
	else if (tot>2)
	{
		flip(fun(1,6));
		for (int i=7;i<=tot;i+=4) 
			flip(fun(i,i+3));
	}
	else
	{
		vector<int> node;
		for (int i=1;i<=n;i++)
		{
			if (!(deg[i]&1)) node.psb(i);
			if (node.size()==4) break;
		}
		vector<int> op=node;
		op.psb(odd[1]), op.psb(odd[2]);
		flip(op); flip(node);
	}
}

int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	
	cin >> n >> m;
	while (m--) 
	{
		int x,y; cin >> x >> y;
		if (x>y) swap(x,y);
		mp[get(x,y)]=1;
		deg[x]++, deg[y]++;
	}
	work();
	
	decode();
	for (int i=0;i<G[1].size();i+=2) 
		flip({1,G[1][i],G[1][i^1]});
	decode();
	for (int u=2;u<=n;u++)
		for (int v : G[u])
			flip({1,u,v});
	 
	cout << ans.size() << "\n";
	for (auto t : ans)
	{
		cout << t.size() << " ";
		for (int x : t) cout << x << " ";
		cout << "\n";
	}
	  
	return 0;
}
```
:::
