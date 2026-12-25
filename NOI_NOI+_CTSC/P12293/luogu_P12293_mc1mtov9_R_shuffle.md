先考虑一步转化，显然我们可以认为每个位置都有球，没有输入的位置就认为是有权值为 $1$ 的球即可。

显然，我们会合并的数都是一个连续段，那么我们不妨考虑一个连续段的贡献。假设这个连续段是 $[l,r]$，那么显然我们要求不能和 $l-1$ 或 $r+1$ 合并。不妨考虑设 $f_{b,c}$ 表示 $[b,c]$ 的小球合并，且不和 $b-1$ 或 $c+1$ 合并的概率。那么转移是不好转移的，因为我们并不知道其他状态对这种状态的贡献。但是我们发现 $T$ 和 $n$ 的范围一样，这就启发我们考虑直接把坐标带进去。这样我们不妨设 $f_{l,r}$ 表示四个小球分别在 $l-1,l,r,r+1$ ，$l,r$ 最终合并且不和 $l-1,r+1$ 合并的概率。但是我们发现不合并的问题比较难处理，所以只考虑合并。模拟一下小球的移动，我们有：
$$
f_{l,r}=\frac{1}{4}(f_{l+1,r}+f_{l+1,r+1}+f_{l,r+1}+f_{l,r})
$$
显然，移项后能得到：
$$
f_{l,r}=\frac{1}{3}(f_{l+1,r}+f_{l,r+1}+f_{l+1,r+1})
$$
考虑处理一下不合并的情况，不妨设 $g_{l,r}$ 表示有两个小球分别在 $l,r$，最后没有合并的概率，同样还是模拟小球的移动，可以得到与上面的式子类似的式子。

那么有了 $f,g$ ，我们显然就可以考虑同时能保证中间合并且两边不合并的答案了。同时更进一步，我们可以得到 $tot_{i,j,k,l}$，表示满足 $j$ 和 $k$ 最终合并，且 $i,l$ 最终不会合并到 $j,k$ 上的概率。这样就没问题了。注意一些细节即可。

实际上，真正实现的时候可以把向右走改成向左走，这样就可以写递增的循环，不会那么难受。同时，由于一些边界情况以及处理更加方便，实际上我们求了 $6$ 个数组，分别表示两个合并，两个不合并，三个后两个合并且不与前一个合并，三个前两个合并并且不与后一个合并，四个合并中间两个且不和两端合并。实际上求的时候也是按照上述顺序求的。


```cpp
/*胡金梁*/
#include<bits/stdc++.h>
using namespace std;
#define __MY_TEST__ 0
#define int long long
inline int read()
{
	int f=1,re=0;
	char ch=getchar();
	while(!isdigit(ch)){ if(ch=='-') f=-1; ch=getchar();}
	while( isdigit(ch)) re=(re<<3)+(re<<1)+(ch^'0'),ch=getchar();
	return re*f;
}
const int mod=998244353;
int ksm(int a,int b)
{
	int k=1;
	while(b)
	{
		if(b&1) k*=a,k%=mod;
		a*=a,a%=mod;
		b/=2;
	}
	return k;
}
int i3=ksm(3,mod-2),i7=ksm(7,mod-2),i15=ksm(15,mod-2);
int x[105],y[105],cfd[105][105],ufd[105][105],pre[105][105][105],mid[105][105][105],suf[105][105][105],tot[105][105][105][105];
signed main()
{
#if __MY_TEST__
	freopen(".in","r",stdin);
	freopen(".out","w",stdout);
#endif
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	int n=read(),T=read();
	for(int i=n;i;i--) x[i]=T-read(),y[i]=read();
	for(int i=1;i<=T;i++) ufd[0][i]=1,cfd[i][i]=1;
	for(int i=1;i<=T;i++)
	{
		for(int j=i+1;j<=T;j++)
		{
			cfd[i][j]=(cfd[i-1][j]+cfd[i-1][j-1]+cfd[i][j-1])*i3%mod;
			ufd[i][j]=(ufd[i-1][j]+ufd[i-1][j-1]+ufd[i][j-1])*i3%mod;
		}
	}
	for(int i=1;i<=T;i++) for(int j=i;j<=T;j++) pre[0][i][j]=cfd[i][j],pre[i][j][j]=ufd[i][j];
	for(int i=1;i<=T;i++) for(int j=i+1;j<=T;j++) for(int k=j+1;k<=T;k++) pre[i][j][k]=(pre[i-1][j][k]+pre[i-1][j][k-1]+pre[i-1][j-1][k]+pre[i-1][j-1][k-1]+pre[i][j][k-1]+pre[i][j-1][k]+pre[i][j-1][k-1])*i7%mod;
	for(int i=0;i<=T;i++) for(int j=i+1;j<=T;j++) suf[i][i][j]=ufd[i][j];
	for(int i=1;i<=T;i++) for(int j=i+1;j<=T;j++) for(int k=j+1;k<=T;k++) suf[i][j][k]=(suf[i-1][j][k]+suf[i-1][j][k-1]+suf[i-1][j-1][k]+suf[i-1][j-1][k-1]+suf[i][j][k-1]+suf[i][j-1][k]+suf[i][j-1][k-1])*i7%mod;
	for(int i=0;i<=T;i++) for(int j=i+1;j<=T;j++) mid[0][i][j]=ufd[i][j];
	for(int i=1;i<=T;i++) for(int j=i+1;j<=T;j++) for(int k=j+1;k<=T;k++) mid[i][j][k]=(mid[i-1][j][k]+mid[i-1][j][k-1]+mid[i-1][j-1][k]+mid[i-1][j-1][k-1]+mid[i][j][k-1]+mid[i][j-1][k]+mid[i][j-1][k-1])*i7%mod;
	for(int i=0;i<=T;i++) for(int j=i;j<=T;j++) for(int k=j+1;k<=T;k++) tot[0][i][j][k]=suf[i][j][k],tot[i][j][j][k]=mid[i][j][k];
	for(int i=1;i<=T;i++) for(int j=i+1;j<=T;j++) for(int k=j+1;k<=T;k++) for(int l=k+1;l<=T;l++) tot[i][j][k][l]=(tot[i][j][k][l-1]+tot[i][j][k-1][l]+tot[i][j][k-1][l-1]+tot[i][j-1][k][l]+tot[i][j-1][k][l-1]+tot[i][j-1][k-1][l]+tot[i][j-1][k-1][l-1]+tot[i-1][j][k][l]+tot[i-1][j][k][l-1]+tot[i-1][j][k-1][l]+tot[i-1][j][k-1][l-1]+tot[i-1][j-1][k][l]+tot[i-1][j-1][k][l-1]+tot[i-1][j-1][k-1][l]+tot[i-1][j-1][k-1][l-1])%mod*i15%mod;
	int ans=0;
	for(int i=2;i<=n;i++) for(int j=i;j<n;j++)
	{
		int as=1;
		for(int k=i;k<=j;k++) as=as*y[k]%mod;
		ans=(ans+as*tot[x[i-1]][x[i]][x[j]][x[j+1]])%mod;
	}
	for(int j=1;j<n;j++)
	{
		int as=1;
		for(int k=1;k<=j;k++) as=as*y[k]%mod;
		ans=(ans+as*suf[x[1]][x[j]][x[j+1]])%mod;
	}
	for(int i=2;i<=n;i++)
	{
		int as=1;
		for(int k=i;k<=n;k++) as=as*y[k]%mod;
		ans=(ans+as*pre[x[i-1]][x[i]][x[n]])%mod;
	}
	int as=1;
	for(int k=1;k<=n;k++) as=as*y[k]%mod;
	ans=(ans+as*cfd[x[1]][x[n]])%mod;
	cout<<ans<<endl;
}
```
