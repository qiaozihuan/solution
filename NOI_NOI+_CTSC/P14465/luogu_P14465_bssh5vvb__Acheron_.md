本文提供了一种代码实现难度较低的方法。

## 思路

剔除 $k_i\ne -1$ 的部分，贡献最后再算。于是，现在剩余的下标构成一些点，剩余的数值构成一些点，我们相当于在做二分图匹配，把左边的点 $i$ 匹配到右边的点 $j$，这两点匹配的权值为 $c_{\min(|i-j|,m)}$，求所有完美匹配的权值和。

考虑把两边的点混在一起排序，然后从小到大扫描。对于匹配的两点 $i,j$，假设 $i<j$，那么我们强制在 $j$ 的时候考虑其贡献。记 $f_{i,j}$ 表示考虑了前 $i$ 个点，匹配了 $j$ 对的权值和。

当然，这样是转不动的，因为假设我们要选上 $i$ 这个点，我们并不清楚 $c_{\min(|i-j|,m)}$ 这个系数。由于 $m$ 很小，考虑状压。注意到，只有一个点的前 $2m-1$  个点，和点 $i$ 的距离能够 $<m$，其它点的转移系数都是 $c_m$。于是考虑给状态加一维，$f_{i,j,s}$ 表示前 $i$ 个点，匹配了 $j$ 对，后 $2m-1$ 个点的状态时 $s$ 的权值和。

转移考虑点 $i$ 是否匹配。如果匹配，有两种情况。第一是和前 $2m-1$ 个点匹配，第二个是和前面的点匹配，系数都可以简单求；如果不匹配，$f_{i,j,s}$ 转移到 $f_{i+1,j,t}$ 就好。

复杂度 $O(n^2m2^{2m})$。

## code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=105;
const int S=(1<<12)+5;
const int mod=998244353;
int n,m,o,ps,U,cnt,num,ans,res=1,c[N],p[N],f[2][N][S],pr[N<<1][2];
bool vis[N];
pair<int,int> a[N<<1];
void add(int &x,int y){
	x+=y;
	if(x>=mod) x-=mod;
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i=0;i<=m;i++) scanf("%d",&c[i]);
	for(int i=1;i<=n;i++){
		scanf("%d",&p[i]);
		if(p[i]==-1) a[++cnt]=make_pair(i,0);
		else{
			vis[p[i]]=1;
			res=1ll*res*c[min(abs(i-p[i]),m)]%mod;
		}
	}
	for(int i=1;i<=n;i++) if(!vis[i]) a[++cnt]=make_pair(i,1);
	sort(a+1,a+cnt+1);
	for(int i=1;i<=cnt;i++){
		pr[i][0]=pr[i-1][0];
		pr[i][1]=pr[i-1][1];
		pr[i][a[i].second]++;
	}
	U=(1<<2*m-1)-1;
	f[o][0][0]=1;
	for(int i=1;i<=cnt;i++){
		o^=1;
		for(int j=0;j<=i/2;j++){
			for(int s=0,t;s<1<<2*m-1;s++){
				if(!f[o^1][j][s]) continue;
				for(int k=0;k<2*m-1;k++){
					if((s&(1<<k))||i-1-k<1||a[i-1-k].second==a[i].second) continue;
					t=((s|(1<<k))<<1)&U|1;
					add(f[o][j+1][t],1ll*f[o^1][j][s]*c[min(a[i].first-a[i-1-k].first,m)]%mod);
				}
				num=0;
				for(int k=0;k<2*m-1;k++) if((s&(1<<k))==0&&i-1-k>=1&&a[i-1-k].second!=a[i].second) num++;
				num=max(pr[i][a[i].second^1]-num-j,0);
				t=(s<<1)&U|1;
				add(f[o][j+1][t],1ll*f[o^1][j][s]*c[m]%mod*num%mod);
				t=(s<<1)&U;
				add(f[o][j][t],f[o^1][j][s]);
				f[o^1][j][s]=0;
			}
		}
	}
	for(int s=0;s<1<<2*m-1;s++) add(ans,f[o][cnt/2][s]);
	printf("%d",1ll*ans*res%mod);
	return 0;
}
```
