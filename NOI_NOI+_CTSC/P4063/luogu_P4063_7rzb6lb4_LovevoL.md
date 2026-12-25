首先考虑这个数列的一些形态，会发现从前往后可选的区间是不断减小的，也就是说，$L$ 不减，$R$ 不增，$[L,R]$ 表示当前可选数的区间。

自然的想法就是把 $L,R$ 计入状态里，于是考虑令 $f_{i,l,r,j}$ 表示当前考虑到第 $i$ 个数，填完 $A_i$ 后可选区间为 $[l,r]$，并且 $A_i=j$ 的合法序列数。

考虑转移，按照 $A_i,A_{i-1}$ 的大小关系，会有三种情况：

- $A_i>A_{i-1}$，则 $l=A_{i-1}$，那么有：
  $$
  f_{i,l,r,j}\longleftarrow \sum_{k=0}^l f_{i-1,k,r,l}
  $$

- $A_i<A_{i-1}$，则 $r=A_{i-1}$，那么有：
  $$
  f_{i,l,r,j} \longleftarrow \sum_{k=r}^{r_{i-1}} f_{i-1,l,k,r}
  $$

- $A_i=A_{i-1}$，则 $l=r=A_{i-1}$，不妨设 $x=l=r=A_{i-1}$，同时也可能是上面的两个转移，那么有：
  $$
  f_{i,x,x,x}\longleftarrow \sum_{L=1}^{x} \sum_{R=x}^{\max r_i} f_{i,L,R,x}
  $$

随便前缀和一下即可，时间复杂度等于状态数 $O(n V^3)$。

需要注意初始状态应该是 $f_{1,0,\max r_i,k}=1$，以及需要滚动数组。

:::success[Code]

```cpp
#include<bits/stdc++.h>
#define int long long 
#define YUANSHEN ios_base::sync_with_stdio(0);
#define QIDONG cin.tie(0);
#define inf 1e18
#define endl '\n'
#define mod 998244353
#define frein freopen(".in","r",stdin);
#define freout freopen(".out","w",stdout);
#define pii pair<int,int>
using namespace std;
const int maxn=1.5e2+10;

int Ans=0,n,r[maxn],f[maxn][maxn][maxn],mx,sumL[maxn][maxn][maxn],sumR[maxn][maxn][maxn],sumx[maxn];

void Doinit(){
	memset(sumx,0,sizeof(sumx));
	for(int i=0;i<=mx;i++)
		for(int k=1;k<=mx;k++)
			for(int j=k;j<=mx+1;j++)
				sumL[i][j][k]=sumR[i][j][k]=f[i][j][k],
				(sumx[k]+=f[i][j][k])%=mod;
	for(int i=1;i<=mx;i++)
		for(int k=1;k<=mx;k++)
			for(int j=k;j<=mx+1;j++)
				sumL[i][j][k]=(sumL[i-1][j][k]+sumL[i][j][k])%mod;
	for(int i=0;i<=mx;i++)
		for(int k=1;k<=mx;k++)
			for(int j=mx+1;j>=k;j--)
				sumR[i][j][k]=(sumR[i][j+1][k]+sumR[i][j][k])%mod;
	memset(f,0,sizeof(f));
}

signed main(){
	YUANSHEN QIDONG
//	frein freout
	cin>>n;
	for(int i=1;i<=n;i++)cin>>r[i],mx=max(mx,r[i]);
	for(int i=1;i<=r[1];i++)f[0][mx+1][i]=1;
	for(int i=2;i<=n;i++){
		Doinit();
		for(int L=0;L<=r[i];L++)
			for(int j=L+1;j<=r[i];j++)
				for(int R=j+1;R<=mx+1;R++){
					f[L][R][j]=(f[L][R][j]+sumL[L][R][L]+sumR[L][R][R])%mod;
				}
		for(int j=1;j<=r[i];j++){
			f[j][j][j]=(f[j][j][j]+sumx[j])%mod;
			for(int k=j+1;k<=mx;k++)
				f[j][j][j]=(f[j][j][j]+sumR[j][k][k])%mod;
			for(int k=1;k<j;k++)
				f[j][j][j]=(f[j][j][j]+sumL[k][j][k])%mod;
		}
	}
	for(int i=0;i<=r[n];i++)
		for(int j=max(1LL,i);j<=r[n];j++)
			for(int k=j;k<=mx+1;k++)
				Ans=(Ans+f[i][k][j])%mod;
	cout<<Ans;
	return 0;
}
```

:::
