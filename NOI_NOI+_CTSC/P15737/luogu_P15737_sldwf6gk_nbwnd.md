### P15737 [JAG 2024 Summer Camp #2] I Love Square Number

不妨假设所有边权都由 $2$ 这个质因子构成，然后我们重新定义边权为 $cnt\bmod 2$，其中 $cnt$ 为 $2$ 的质因子个数。

重新定义路径的长度为路径权值异或和。

那么原题限制等价于，两点的任意一条路径，权值为 $0$。

我们考虑边长为 $1$ 的每个正方形，边上的三角形也不要忘了。

考虑任意两点是否合法。

如果不合法，那么就会导致整张图都不合法。

这里注意到是无向图。

而且我们可以证明，我们只需要处理这些正方形就行了。

也可以说我们只需要处理每个三角形的任意两点是否合法即可。

证明：

如果整张图不合法等价于对于两条路径 $P_1,P_2$ 形成的一个环上的权值为奇数。

我们知道在某一条路径上的边可以替换为它所在的三角形的其他边，如果这两种方案奇偶性不同那么显然就一定可以得到存在一个环上的权值为奇数。

如果存在无论是哪条路径都可以到这个环上跑一边，改变奇偶性，导致存在非平方边。

推广一下，对于任意权值也是容易的。

然后来考虑计算答案。

我们发现由于对于任意的三角形你无论如何替换都是等价的，所以我们只需要对每个位置固定一种路径，然后点对合法就等价于对于每一种质因子的图，它们权值相同。

我们对每个质因子一起做，就是直接异或哈希。

::::info[Code]
```cpp
mt19937 rnd(time(0));
int a[N][N],b[N][N],c[N][N];
int n;
ull ha[N][N],hb[N][N],hc[N][N];
int stk[M],top;
bool fl[M];
ull h[M];
ull pre[N][N];
map<ull,int> mp;
int ans;

void init()
{
	for(int i=1;i<M;i++) h[i]=rnd();
	for(int i=2;i<M;i++)
	{
		if(!fl[i]) stk[++top]=i;
		for(int j=1;j<=top&&stk[j]*i<M;j++)
		{
			fl[stk[j]*i]=1;
			if(i%stk[j]==0) break;
		}
	}
}

signed main()
{
	init();
	cin>>n;
	for(int i=1;i<n;i++)
		for(int j=1;j<=i;j++)
		{
			cin>>a[i][j];
			int res=a[i][j];
			for(int k=1;stk[k]*stk[k]<=res;k++)
			{
				int cnt=0;
				while(res%stk[k]==0) cnt^=1,res/=stk[k];
				if(cnt) ha[i][j]^=h[stk[k]];
			}
			if(res!=1) ha[i][j]^=h[res];
		}
	for(int i=1;i<n;i++)
		for(int j=1;j<=i;j++)
		{
			cin>>b[i][j];
			int res=b[i][j];
			for(int k=1;stk[k]*stk[k]<=res;k++)
			{
				int cnt=0;
				while(res%stk[k]==0) cnt^=1,res/=stk[k];
				if(cnt) hb[i][j]^=h[stk[k]];
			}
			if(res!=1) hb[i][j]^=h[res];
		}
	for(int i=2;i<=n;i++)
		for(int j=1;j<i;j++)
		{
			cin>>c[i][j];
			int res=c[i][j];
			for(int k=1;stk[k]*stk[k]<=res;k++)
			{
				int cnt=0;
				while(res%stk[k]==0) cnt^=1,res/=stk[k];
				if(cnt) hc[i][j]^=h[stk[k]];
			}
			if(res!=1) hc[i][j]^=h[res];
		}
	for(int i=1;i<n;i++)
		for(int j=1;j<=i;j++)
		{
			if(hb[i][j]!=(ha[i][j]^hc[i+1][j])) 
			{
				cout<<0<<endl;
				return 0;
			}
			if(i==j) continue;
			if(hb[i][j]!=(hc[i][j]^ha[i][j+1])) 
			{
				cout<<0<<endl;
				return 0;
			}
		}
	pre[1][1]=0;
	for(int i=1;i<n;i++)
		pre[i+1][1]=pre[i][1]^ha[i][1];
	for(int i=2;i<=n;i++)
		for(int j=1;j<i;j++)
			pre[i][j+1]=pre[i][j]^hc[i][j];
	for(int i=1;i<=n;i++)
		for(int j=1;j<=i;j++)
			mp[pre[i][j]]++;
	int ans=0;
	for(auto &v:mp)
		ans+=v.second*(v.second-1)/2;
	cout<<ans<<endl;
	return 0;
}
```
::::
