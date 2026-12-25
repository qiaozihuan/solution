首先 $n^2$ 暴力很好想到。这又是一个区间问题，考虑分治，计算跨过中点 $mid$ 的区间的 $f$ 之和。

可以从区间中点向左写一个 DP，向右写一个 DP。$f_{i,0/1,0/1}$ 表示 DP 到 $i$，第一个 $0/1$ 表示 $mid$ 或 $mid+1$ 是不是被选了，第二个 $0/1$ 表示是不是选择第 $i$ 个元素。

枚举左端点 $l$ 对于所有右端点 $r$ 求和：设 $g_{i,j}=\max\{f_{i,j,0},f_{i,j,1}\}$。
区间 $[l,r]$ 的答案就 $ \max\{g_{l,0}+g_{r,0},g_{l,0}+g_{r,1},g_{l,1}+g_{r,0}\}$  但是这个式子可以写成 $g_{l,0}+ \max\{g_{r,0},g_{r,1}\}$ 和 $g_{l,1}+g_{r,0}$ 找最大值。

如果 $g_{l,0}-g_{l,1} \le g_{r,0}-\max\{g_{r,0},g_{r,1}\}$ 这样就必须选后者。

所以将所有的 $g_{r,0}-\max\{g_{r,0},g_{r,1}\}$ 排序，二分找到分界点用前缀和计算.

这题还是强调一个分离变量的技巧，比较大小的时候把和 $l$ 相关的挪到一侧，和 $r$ 相关的挪到另一侧。

具体就是先扫右侧，排序，求右侧前缀，再扫左侧，扫的过程中二分查找点，然后计算贡献。


粘个代码
```
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=998244353;
const int N=2*1e5+10;
int a[N];
int ans=0;
int f[N][2][2],g[N][2],cf[N],gf[N];
int sum1[N],sum2[N];
struct lhx{
	int data,id;
}d[N];
bool amp(lhx x,lhx y){
	return x.data<y.data;
}
int ask(int x,int ls,int rs){
	int l=ls,r=rs;
	while(l<r){
		int mid=(l+r+1)/2;
		if(d[mid].data<=x) l=mid;
		else r=mid-1;
	}
	return l;
}
void solve(int l,int r){
	if(l==r){
		ans=(ans+a[l])%mod;
		return;
	}
	int anss=ans;
	int mid=(l+r)/2;
	f[mid+1][0][0]=f[mid+1][0][1]=f[mid+1][1][0]=0,f[mid+1][1][1]=a[mid+1];
	g[mid+1][0]=f[mid+1][0][0];
	g[mid+1][1]=f[mid+1][1][1];
	d[mid+1].data=g[mid+1][0]-max(g[mid+1][0],g[mid+1][1]);
	d[mid+1].id=mid+1;
	for(int i=mid+2;i<=r;i++){
		f[i][0][0]=max(f[i-1][0][0],f[i-1][0][1]);
		f[i][1][0]=max(f[i-1][1][0],f[i-1][1][1]);
		f[i][0][1]=f[i-1][0][0]+a[i];
		f[i][1][1]=f[i-1][1][0]+a[i];
		g[i][0]=max(f[i][0][0],f[i][0][1]);
		g[i][1]=max(f[i][1][0],f[i][1][1]);
		d[i].data=g[i][0]-max(g[i][0],g[i][1]);
		d[i].id=i;
	}
	sort(d+mid+1,d+r+1,amp);
	sum1[mid]=sum2[mid]=sum1[r+1]=sum2[r+1]=0;
	for(int i=mid+1;i<=r+1;i++){
		sum1[i]=sum1[i-1]+g[d[i].id][0];
		sum2[i]=sum2[i-1]+max(g[d[i].id][0],g[d[i].id][1]);
	}
	f[mid][0][0]=f[mid][0][1]=f[mid][1][0]=0,f[mid][1][1]=a[mid];
	g[mid][0]=f[mid][0][0];
	g[mid][1]=f[mid][1][1];
	int j=ask(g[mid][0]-g[mid][1],mid,r);
	ans=(ans+g[mid][0]*(j-mid)%mod+sum2[j]+sum1[r]-sum1[j]+g[mid][1]*(r-j)%mod+mod)%mod;
	for(int i=mid-1;i>=l;i--){
		f[i][0][0]=max(f[i+1][0][0],f[i+1][0][1]);
		f[i][1][0]=max(f[i+1][1][0],f[i+1][1][1]);
		f[i][0][1]=f[i+1][0][0]+a[i];
		f[i][1][1]=f[i+1][1][0]+a[i];
		g[i][0]=max(f[i][0][0],f[i][0][1]);
		g[i][1]=max(f[i][1][0],f[i][1][1]);
		int j=ask(g[i][0]-g[i][1],mid,r);
		ans=(ans+g[i][0]*(j-mid)%mod+sum2[j]+sum1[r]-sum1[j]+g[i][1]*(r-j)%mod+mod)%mod;
	}
	solve(l,mid),solve(mid+1,r);
}
signed main(){
	int n;
	scanf("%lld",&n);
	for(int i=1;i<=n;i++){
		scanf("%lld",&a[i]);
	}
	solve(1,n);
	cout<<ans<<endl;
}
/*
10
850534838 749655434 745817507 991867417 645519349 373697182 427765279 182404140 260664174 366393413

5
1 3 3 2 4
*/
```
