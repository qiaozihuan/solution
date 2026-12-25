首先将 A，B 按时间排序。最暴力的 DP 是 $dp_{0/1,i,j,t}$ 表示 A，B 分别完成了前缀 $i$ 和 $j$，上一个完成的是 A 还是 B，目前时间是 $t$ 的最小代价，转移直接枚举下一个做 A 还是 B 即可，如果选择不同的就需要将时间 $+T$ 并取 $\max$。由于 $t$ 的值域过大，暴力实现的时候使用 map，可以获得 $40$ 分。原因是 $t$ 只可能是某个 $a_i$ 或 $b_i$ 加上 $kT$，复杂度 $O(n^4)$。

状态数太大几乎不行，这启发我们换个状态，$dp_{0/1,i,j}$ 直接表示 A，B 分别完成了前缀 $i$ 和 $j$，上一个完成的是 A 还是 B，目前时间恰好就是上一个的时间的最小代价。注意到这样我们省去了 $t$ 这一维，但转移会较为复杂。我们需要从 $dp_{0/1,i,j}$ 转移到许多状态，也就是用 $a_i$ 开始每次 $+T$ 交替走所产生的贡献。统计这些贡献看起来不容易，但可以发现从 $(i,j)$ 出发如果要求每次都必须产生交叉的贡献，那么走法是唯一的，并且容易计算。那么每次统计所有交叉的贡献，需要 $O(n)$ 转移，复杂度 $O(n^3)$。这里用刷表实现。

```cpp
const int N=5005;
int n,m,s; 
ll t,a[N],b[N],ans=inf;
ll dp[2][N][N];

void update(bool tp,int x,int y,ll k,ll res)
{
	while (x<n||y<m)
	{
		if (tp==0)
		{
			while (x<n&&a[x+1]<=k) res+=k-a[x+1],x++;
			if (x<n) chkmin(dp[0][x+1][y],res);
			if (y==m) break;
			if (b[y+1]<k+t) k+=t,res+=k-b[y+1],y++,tp^=1;
			else 
			{
				chkmin(dp[1][x][y+1],res);
				break;
			}
		}
		else
		{
			while (y<m&&b[y+1]<=k) res+=k-b[y+1],y++;
			if (y<m) chkmin(dp[1][x][y+1],res);
			if (x==n) break;
			if (a[x+1]<k+t) k+=t,res+=k-a[x+1],x++,tp^=1;
			else 
			{
				chkmin(dp[0][x+1][y],res);
				break;
			}
		}
	}
	if (x==n&&y==m) chkmin(ans,res);
}

int main()
{
	ios_base::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> s >> t;
	rep(i,1,s)
	{
		char x;
		cin >> x;
		if (x=='A')
		{
			++n;
			cin >> a[n];
		}
		else
		{
			++m;
			cin >> b[m];
		}
	}
	sort(a+1,a+n+1),sort(b+1,b+m+1);
	rep(i,0,n) rep(j,0,m) dp[0][i][j]=dp[1][i][j]=inf;
	dp[0][0][0]=0,dp[1][0][0]=0;
	rep(i,0,n) rep(j,0,m)
	{
		if (i!=n) chkmin(dp[0][i+1][j],dp[0][i][j]);
		if (j!=m) chkmin(dp[1][i][j+1],dp[1][i][j]);
		update(0,i,j,a[i],dp[0][i][j]);
		update(1,i,j,b[j],dp[1][i][j]);
	}
	chkmin(ans,min(dp[0][n][m],dp[1][n][m]));
	cout << ans;
	return 0;
}
```

当然这个复杂度还是过不去，但是我们已经把刚才的三维以上的状态改成了二维状态，线性转移了。那么现在的目标就是优化这个转移函数。

对这个转移函数进行观察，考虑传进去的参数 $tp=0$ 且 $x$ 固定，那么我们只要考虑 $b_{y+1}<k+T$ 的情况，且在这个情况下 $y$ 就会直接一路移动到第一个 $>k+T$ 的位置。所以对于相同的 $x$ 传进来不同的 $y$，我们发现 $k$ 值的变化是相同的。所以我们对“移动到第一个 $>k+T$ 的位置”的过程记忆化，就可以实现对于一个 $x$，转移函数均摊 $O(n)$。总复杂度 $O(n^2)$，可以通过这个题。

具体记忆化的过程可以参考代码，总之就是在刚才的刷表法基础上添加了几行代码，从而省去了无效操作。

```cpp
const int N=5005;
int n,m,s; 
ll t,a[N],b[N],ans=inf;
ll dp[2][N][N],g[2][N][N];

void update(bool tp,int x,int y,ll k,ll res)
{
	if (tp==0&&y<m&&b[y+1]<k+t)
	{
		k+=t,res+=k-b[y+1],y++,tp^=1;
		chkmin(res,g[0][x][y]);
		if (y<m&&b[y+1]<=k) 
		{
			chkmin(g[0][x][y+1],res+k-b[y+1]);
			return;
		}
		else
		{
			chkmin(dp[1][x][y+1],res);
		}
	}
	else if (tp==1&&x<n&&a[x+1]<k+t)
	{
		k+=t,res+=k-a[x+1],x++,tp^=1;
		chkmin(res,g[1][x][y]);
		if (x<n&&a[x+1]<=k) 
		{
			chkmin(g[1][x+1][y],res+k-a[x+1]);
			return;
		}
		else
		{
			chkmin(dp[0][x+1][y],res);
		}
	}
	while (x<n||y<m)
	{
		if (tp==0)
		{
			while (x<n&&a[x+1]<=k) res+=k-a[x+1],x++;
			if (x<n) chkmin(dp[0][x+1][y],res);
			if (y==m) break;
			if (b[y+1]<k+t) k+=t,res+=k-b[y+1],y++,tp^=1;
			else 
			{
				chkmin(dp[1][x][y+1],res);
				break;
			}
		}
		else
		{
			while (y<m&&b[y+1]<=k) res+=k-b[y+1],y++;
			if (y<m) chkmin(dp[1][x][y+1],res);
			if (x==n) break;
			if (a[x+1]<k+t) k+=t,res+=k-a[x+1],x++,tp^=1;
			else 
			{
				chkmin(dp[0][x+1][y],res);
				break;
			}
		}
	}
	if (x==n&&y==m) chkmin(ans,res);
}

int main()
{
	ios_base::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> s >> t;
	rep(i,1,s)
	{
		char x;
		cin >> x;
		if (x=='A')
		{
			++n;
			cin >> a[n];
		}
		else
		{
			++m;
			cin >> b[m];
		}
	}
	sort(a+1,a+n+1),sort(b+1,b+m+1);
	n=unique(a+1,a+n+1)-a-1;
	m=unique(b+1,b+m+1)-b-1;
	rep(i,0,n) rep(j,0,m) dp[0][i][j]=dp[1][i][j]=inf;
	rep(i,0,n) rep(j,0,m) g[0][i][j]=g[1][i][j]=inf;
	dp[0][0][0]=0,dp[1][0][0]=0;
	rep(i,0,n) rep(j,0,m)
	{
		if (i!=n) chkmin(dp[0][i+1][j],dp[0][i][j]);
		if (j!=m) chkmin(dp[1][i][j+1],dp[1][i][j]);
		update(0,i,j,a[i],dp[0][i][j]);
		update(1,i,j,b[j],dp[1][i][j]);
	}
	chkmin(ans,min(dp[0][n][m],dp[1][n][m]));
	cout << ans;
	return 0;
}
```
