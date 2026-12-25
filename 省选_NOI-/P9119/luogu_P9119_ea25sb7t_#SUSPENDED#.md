好题耶，~~模拟赛状压还挂了 $5$ 分~~。
## 思路
考虑状压 dp。设状态 $dp_{u,p}$ 表示到达点 $u$ 后状态为 $p$ 的最小值，则有转移：
$$dp_{v,p'}=\min(dp_{u,p}+\operatorname{dis}(u,v))$$
其中 $p'$ 为新状态，时间复杂度 $O(n^2\times 2^n)$，需要优化。  

不难发现，不交叉的路线比交叉的路线更优，可以用三角形三边关系证明。  
所以考虑区间 dp，先破环成链，然后设状态 $dp_{l,r,p}$ 表示已经走过区间 $\left[l,r\right]$ 并到达点 $l$ 或 $r$，于是有转移方程（这里以 $p=0$ 示范）：
$$dp_{l,r,0}=\min(dp_{l+1,r,0}+\operatorname{dis}(l,l+1),dp_{l+1,r,1}+\operatorname{dis}(l,r))$$
$p=1$ 同理。

输出方案只需要记录转移路径即可。

警示后人：
- 注意精度要用 `long double` 和 `sqrtl`。
- $y_i$ 可能全都小于等于 $0$。
- 由于破环成链，所以数组要开到 $2$ 倍大小。
## 代码
```cpp
const int N=2000+8;
int n,k;
int ans[N];
double dp[N][N][2];
double x[N],y[N];
double dis(int i,int j) 
{
	double qwq=(x[i]-x[j])*(x[i]-x[j]),QWQ=(y[i]-y[j])*(y[i]-y[j]);
	return sqrtl(qwq+QWQ);
}
int w[N][N][2];
signed main()
{
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n;
	y[k]=-1e18;
	for(int i=1;i<=n;i++) 
	{
		cin>>x[i]>>y[i];
		if(y[k]<y[i]) k=i;
	}
	for(int i=1;i<=n;i++) x[i+n]=x[i],y[i+n]=y[i];
	for(int i=1;i<=2*n;i++) 
		for(int j=1;j<=2*n;j++)
			dp[i][j][0]=dp[i][j][1]=1e18;
	dp[k][k][0]=dp[k][k][1]=0;
	dp[k+n][k+n][0]=dp[k+n][k+n][1]=0;
	for(int len=2;len<=n;len++)
		for(int l=1,r;l<=2*n-len+1;l++)
		{
			r=l+len-1;
			if(dp[l+1][r][0]+dis(l,l+1)>dp[l+1][r][1]+dis(l,r)) 
				dp[l][r][0]=dp[l+1][r][1]+dis(l,r),w[l][r][0]=1;
			else 
				dp[l][r][0]=dp[l+1][r][0]+dis(l,l+1),w[l][r][0]=0;
			if(dp[l][r-1][0]+dis(l,r)>dp[l][r-1][1]+dis(r-1,r))
				dp[l][r][1]=dp[l][r-1][1]+dis(r-1,r),w[l][r][1]=1;
			else
				dp[l][r][1]=dp[l][r-1][0]+dis(l,r),w[l][r][1]=0;
			//转移加记录路径 
		}
	int l,r,p,id=n;double mx=1e18;
	for(int i=1;i<=n;i++)
	{
		if(mx>dp[i][i+n-1][0]) mx=dp[i][i+n-1][0],p=0,l=i,r=i+n-1;
		if(mx>dp[i][i+n-1][1]) mx=dp[i][i+n-1][1],p=1,l=i,r=i+n-1;	
	}
	while(l<=r)
	{
		ans[id--]=(p?r:l);
		int np=w[l][r][p];
		if(p==0) l=l+1;
		else r=r-1;
		p=np;
		//记录方案 
	}
	for(int i=1;i<=n;i++) cout<<(ans[i]>n?ans[i]%n:ans[i])<<" ";
	return 0;
}
```
