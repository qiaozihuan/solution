考虑暴力是 $f_{i,j,k}$ 表示走到了 $(i,j)$，乘积是 $k$ 的方案数，转移比较简单，这样显然无法通过。考虑改为 $f_{i,j,k}$ 表示走到了 $(i,j)$，乘积再乘 $k$ 才能 $\ge n$ 的方案数，转移跟前面类似，但是我们发现这个 $k$ 一定可以表示成 $\lceil\dfrac{n}{i}\rceil$，由于整除分块，这个的取值只有 $\mathcal O(\sqrt n)$ 个，所以将第三维离散化，第一维滚动数组即可，时间复杂度 $\mathcal O(rc\sqrt n)$。

```cpp
#include<bits/stdc++.h>
#define mod 1000000007
using namespace std;
int r,s,n,a[305][305],f[2][305][2005],b[1000005],m,fr[1000005],d;
int ceil(int a,int b){return(a%b==0)?a/b:a/b+1;}
void add(int&a,int b){a+=b;if(a>=mod)a-=mod;}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>r>>s>>n;
	for(int i=1;i<=r;i++)for(int j=1;j<=s;j++)cin>>a[i][j];
	for(int i=1;i<=n;i++)b[++m]=ceil(n,i);
	sort(b+1,b+m+1),m=unique(b+1,b+m+1)-b-1;
	for(int i=1;i<=m;i++)fr[b[i]]=i;
	f[d=1][1][fr[ceil(n,a[1][1])]]=1;
	for(int i=1;i<=r;i++){ 
		for(int j=1;j<=s;j++)for(int k=1;k<=m;k++){
			if(i<r)add(f[d^1][j][fr[ceil(b[k],a[i+1][j])]],f[d][j][k]);
			if(j<s)add(f[d][j+1][fr[ceil(b[k],a[i][j+1])]],f[d][j][k]);
			if(i<r)f[d][j][k]=0;
		}
		d^=1;
	}
	cout<<f[d^1][s][fr[1]];
	return 0;
}
```
