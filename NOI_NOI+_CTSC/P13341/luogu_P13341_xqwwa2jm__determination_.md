容易发现 $n=13$ 的情况是好做的：给 $i$ 分配 $[0,12]$ 内除了 $i$ 的所有数。

考虑将情况扩展到 $n=13k$ 的情况，直接将 $k$ 个 $13\times 12$ 的矩形拼接就好了。

更进一步的，发现 $n=d+1(12\bmod d=0)$ 是好做的。给他拆成若干个 $n\times d$ 的矩形，按照上面的方式拼接即可。

举个例子，比如 $d=3,n=4$ 的情况，我们把这个 $4\times 12$ 的矩形填数方案拆成 3 个 $4\times 3$ 的矩形。每个矩形都按照上面的方式填数。最后填出来是这个样子：

```
1 2 3  5 6 7  9 10 11  13 14 15
0 2 3  4 6 7  8 10 11  12 14 15
0 1 3  4 5 7  8 9 11   12 13 15
0 1 2  4 5 6  8 9 10   12 13 14
```

可以发现这种情况是合法的。用扩展到 $13k$ 的方式可以扩展到 $n$ 为 $1,2,3,4,5,7,13$ 任意相加的情况。直接做个背包可以做到 66 分。


注意到其实 $n=\binom{d+k}{d}$ 的情况也是可以这么做的，无非是空 1 个位置改成空 $k$ 个位置就好了。预处理出来然后背包就做完了。

[AC link.](https://www.luogu.com.cn/record/278780449)

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int mod=998244353,inf=0x3f3f3f3f3f3f3f3f;
const int N=60+10,M=2e5+10;
mt19937 rnd(random_device{}());
int n=50,m=12;
int cost[N],C[N][N],f[N],fr[N];
vector<vector<int>>res[N];//x 行的矩阵长什么样 
pair<int,int>g[N];
int output[N][20],tot;
void solve(int x,int n)
{
	if(!n)return;
	solve(x+fr[n],n-fr[n]);
	n=fr[n];
	int p1=g[n].first,p2=g[n].second;
	for ( int i = 1 ; i <= m ; i+=p1 )
	{
		for ( int j = 0 ; j < n ; j++ )
			for ( int k = 0 ; k < p1 ; k++ )
				output[j+x][i+k]=res[n][j][k]+tot;
		tot+=p1+p2;
	}
}

void dfs(vector<vector<int>>&vec,int n,int m,vector<int>vec2)//n 个位置 1，m 个位置 0 
{
	if(n==0&&m==0)return vec.push_back(vec2),void();
	if(m)dfs(vec,n,m-1,vec2);
	if(n)
	{
		vec2.push_back(n+m-1);
		dfs(vec,n-1,m,vec2);
	}
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	C[0][0]=1;
	for ( int i = 1 ; i <= n ; i++ )
	{
		C[i][0]=1;
		for ( int j = 1 ; j <= i ; j++ )
			C[i][j]=C[i-1][j-1]+C[i-1][j];
	}
	memset(cost,0x3f,sizeof(cost));
	for ( int i = 1 ; i <= m ; i++ )
	{
		if(m%i)continue;
		int w=m/i;
		for ( int j = (i==1?0:1) ; i+j<=n ; j++ )
		{
			if(C[i+j][i]>n)break;
			if(cost[C[i+j][i]]>w*(i+j))cost[C[i+j][i]]=w*(i+j),g[C[i+j][i]]={i,j};
		}
	}
	
//	cerr << "debug\n";
	
	for ( int i = 1 ; i <= n ; i++ )
	{
		int yx=g[i].first,kx=g[i].second;
		dfs(res[i],yx,kx,{});
//		cerr << i <<":\n";
//		for ( auto x:res[i] )
//		{
//			for ( auto y:x )cerr << y << " ";
//			cerr << endl;
//		}
//		for ( int j = 0 ; j < (1ll<<yx+kx) ; j++ )
//		{
//			if(__builtin_popcount(j)!=yx)continue;
//			vector<int>vec(0);
//			for ( int k = 0 ; k < (yx+kx) ; k++ )
//				if((j>>k)&1)vec.push_back(k);
//			res[i].push_back(vec);
//		}
	}
	
//	cerr << "debug\n";
	
	memset(f,0x3f,sizeof(f));
	f[0]=0;
	for ( int i = 1 ; i <= n ; i++ )
		for ( int j = 1 ; j <= i ; j++ )
			if(f[i]>f[i-j]+cost[j])
				f[i]=f[i-j]+cost[j],fr[i]=j;
	
//	for ( int i = 1 ; i <= n ; i++ )cerr << cost[i] << endl;
//	for ( int i = 1 ; i <= n ; i++ )cerr << f[i] << " ";
//	cerr << endl;
	
	cin >> n;
	solve(1,n);
	for ( int i = 1 ; i <= n ; i++ )
	{
		for ( int j = 1 ; j <= m ; j++ )
			cout << output[i][j] << " ";
		cerr << endl;
	}
	return 0;
}
```
