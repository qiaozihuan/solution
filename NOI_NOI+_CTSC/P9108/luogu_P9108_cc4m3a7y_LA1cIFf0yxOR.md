首先有一个 dp：$f_{i,l,r}$ 表示当前第 $i$ 行的木条在第 $l$ 到 $r$ 段涂防水剂的方案数。

于是有 $f_{i,l,r}=\sum\limits_{L\le r,l\le R}f_{i-1,L,R}$。

这个东西复杂度巨大，因此考虑优化。

随便输入一个，观察 $f_1$ 与 $f_2$ 各项，能够发现几个性质（发现它们的难度逐级递增）：

1. $f_{i,l,r}=f_{n-r+1,n-l+1}$
1. $f_{i,l,r}=f_{i,1,r}+f_{i,l,n}-f_{i,1,n}$
1. $f_{i,1,r}=f_{1,r-1}+\sum\limits_{j\ge r}f_{i-1,r,j}$

接下来我们逐个证明。

第一个比较简单，因为它是左右对称的。

第二个就从 dp 的状态来考虑。

如果一个区间能与 $[l,r]$ 相交，那么它一定可以同时与 $[1,r]$ **和** $[l,n]$ 相交。

但是其它所有区间也会与这两个中的 **恰好一个** 相交，而且上面说的这些区间会被算两次，因此我们再容斥去掉一个 $[1,n]$ 即可。

第三个也类似。

对于区间 $[1,r-1]$ 和 $[1,r]$，后者比前者会多出一些方案。这些方案对应的区间与 $[1,r-1]$ 的交为空，但是与 $[1,r]$ 的交非空。

容易想到只有左端点为 $r$ 的区间满足条件，因此它们的差即为对应行的和。

根据上述性质，我们可以将数组缩成两个二维的：

- $a_{i,j}=f_{i,1,j}$；
- $s_{i,j}=\sum\limits_{k\ge j}f_{i,j,k}$。

用它们替换上面的性质得到一些式子就可以直接递推了，答案是 $\sum\limits_{i}s_{n,i}$。

code：

```cpp

void __SOLVE__(int _case){
	cin>>n>>m>>mod;
	vector<vector<int>>s(2,vector<int>(m+1));
	vector<vector<int>>a(2,vector<int>(m+1));
	for(int i=1;i<=m;i++)s[1][i]=m-i+1;
	for(int i=2;i<=n;i++){
		for(int j=1;j<=m;j++)a[i&1][j]=(a[i&1][j-1]+s[!(i&1)][j])%mod;
		int curs=0;
		for(int j=m;j;j--)s[i&1][j]=((((curs+=a[i&1][j])%=mod)+1ll*(m-j+1)*a[i&1][m-j+1]%mod)%mod+mod-1ll*(m-j+1)*a[i&1][m]%mod)%mod;
	}
	int ans=0;
	for(int i=1;i<=m;i++)(ans+=s[n&1][i])%=mod;
	cout<<ans<<endl;
}
```
