## 分析

观察题目条件。发现对任意两条 $i\rightarrow j$ 的路径，都要满足其中所有边的边权和为偶数，而这种要求也是充分的，因此对以上所有边集建出异或方程组跑高斯消元即可得到答案（异或方程组解的数量等于 $2$ 的自由元数量次幂）。

然而方程组数量是指数级的，需要优化。考虑枚举每个 $i$ 为根建出 dfs 树，则只考虑包含恰好一条非树边的限制即可，因为其他限制可以被这样的限制异或得到。那么方程数量降为 $O(nm)$，时间复杂度 $O(\frac{nm^3}{w})$，常数非常小，可以通过。

这种找环基的优化思路在 P4151，P1477，CF1835D，CF1515G 等很多题中都有体现。

## 代码

```cpp
/*
  author: honglan0301
  Sexy_goodier _ xiaoqing
 */
#include <iostream>
#include <cstring>
#include <algorithm>
#include <cstdio>
#include <cctype>
#include <queue>
#include <map>
#include <unordered_map>
#include <cstdlib>
#include <ctime>
#include <vector>
#include <cmath>
#include <random>
#include <set>
#include <bitset>
#include <assert.h>
using namespace std;
#define mp make_pair
#define pb push_back
#define fi first
#define se second
#define int long long
#define mod 1000000007
#define G 3
#define Gi 332748118
mt19937 rnd(time(0));
mt19937_64 rndl(time(0));

int ksm(int x,int k) {int na=1; for(int i=1;i<=k;i<<=1) {if(i&k) na=na*x%mod; x=x*x%mod;} return na;}

int n,m,u,v,vis[405];
vector <pair<int,int>> e[405];
bitset <405> nr[405],cf[405];
bitset <405> p[405];
int ok[405];

void ins(bitset <405> nr)
{
	for(int i=m;i>=1;i--)
	{
		if(nr[i]&&!ok[i]) {ok[i]=1; p[i]=nr; return;}
		else if(nr[i]&&ok[i]) nr^=p[i];
	}
}
void dfs(int x)
{
	vis[x]=1;
	for(auto i:e[x])
	{
		if(!vis[i.fi]) nr[i.fi]=nr[x],nr[i.fi][i.se]=1,dfs(i.fi);
		else ins(nr[x]^nr[i.fi]^cf[i.se]);
	}
}

signed main()
{
	cin>>n>>m;
	for(int i=1;i<=m;i++) cin>>u>>v,e[u].pb(mp(v,i)),cf[i][i]=1;
	for(int i=1;i<=n;i++) nr[i].reset(),memset(vis,0,sizeof(vis)),dfs(i);
	int tot=m; 
	for(int i=1;i<=m;i++) tot-=ok[i];
	cout<<ksm(2,tot)<<endl;
}
```
