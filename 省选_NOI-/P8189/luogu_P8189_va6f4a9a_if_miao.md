好高级的 $O(n^22^n)$。

如果 $i$ 能换成 $j$ 就连有向边 $(i,j)$，则任意一个置换环均为可行的更换方案，特别地，单点也算做一个置换环。

记 $g_S$ 表示集合 $S$ 拆分成若干个置换环的方案数，记一次询问的集合分别为 $S_1,S_2$，答案即为 $g_{S_1}\times g_{S_2}$。

只定义 $g$ 显然是做不了 $2^n$ 转移的，于是定义 $f_{i,S}$ 表示集合 $S$ 中划分出若干个置换环以及一条 $\text{lowbit(S)}\to i$ 的链的方案数。

起点为 $\text{lowbit(S)}$ 的原因是拆出一个点集作为置换环会把很多个点都当成起点算一遍，于是我们需要固定一个起点。

转移可以填表刷表一起用。$g_{S}$ 可以把 $f_{i,S}$ 中 $i\to\text{lowbit(S)}$ 有边的链合起来变成一个新的环，所以有 $g_{S}=\sum_{i=\text{lowbit(S)}}[i\in S\wedge(i,\text{lowbit(S)})=1]f_{i,S}$。

$g_S$ 可以通过新开一条起点小于 $\text{lowbit(S)}$ 的链，即对于 $\forall i\le\text{lowbit(S)}$，有转移 $f_{i,S\cup\{i\}}\leftarrow f_{i,S\cup\{i\}}+g_{S}$。

$f_{i,S}$ 也可以在链上拓展一个新的点，即对于 $\forall j\notin S,j>\text{lowbit(S)}$，有转移 $f_{j,S\cup\{j\}}\leftarrow f_{j,S\cup\{j\}}+[(i,j)=1]f_{i,S}$。

将以上三个转移方程结合即可。

```cpp
#include <bits/stdc++.h>
#define lint __int128
#define int long long
#define fi first
#define se second
#define Il inline
#define vec vector
#define pb push_back
#define IT ::iterator
#define p_q priority_queue

using namespace std;
typedef long long ll;
typedef pair<int,int> pii;
typedef double db;
const int N=18;
const db eps=1e-9,pi=acos(-1.0);

mt19937 rnd(time(0));
Il int rint(int l,int r){return rnd()%(r-l+1)+l;}

Il int lowbit(int x){return x&(-x);}

int n,a[N+5][N+5],ps[N+5],g[(1<<N)+5],f[N+5][(1<<N)+5],Q;
bool c[N+5][N+5];

signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;for(int i=1;i<=n;i++)for(int j=1;j<=n;j++){cin>>a[i][j];if(a[i][j]==i)ps[i]=j;}
	for(int i=1;i<=n;i++)for(int j=1;j<=ps[i];j++)c[i][a[i][j]]=1;
	g[0]=f[0][0]=1;
	for(int i=0,p=0;i<(1<<n);i++){
		for(int j=1;j<=n;j++)if(i&(1<<(j-1))){p=j;break;}
		if(p)for(int j=p;j<=n;j++)if((i&(1<<(j-1)))&&c[j][p])g[i]+=f[j][i];
		for(int j=1;j<(p?p:n+1);j++)f[j][i+(1<<(j-1))]+=g[i];
		if(p)for(int j=p;j<=n;j++)if(i&(1<<(j-1)))for(int k=p;k<=n;k++)if(!(i&(1<<(k-1)))&&c[j][k])f[k][i+(1<<(k-1))]+=f[j][i];
	}
	cin>>Q;
	while(Q--){
		string s;cin>>s;int t=0;for(int i=0;i<n;i++)if(s[i]=='H')t|=(1<<i);
		cout<<g[t]*g[t^((1<<n)-1)]<<'\n';
	}
    return 0;
}
```
