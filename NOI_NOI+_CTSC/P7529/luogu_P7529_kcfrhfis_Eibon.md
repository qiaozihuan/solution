从第四个点开始考虑，思考何时可以凑出三条边，不难发现，如果想凑出三条边，那么形成的图形依然是一个大三角形被分成许多小三角形的样子。

如果该点在原来的三角形的内侧，那么会形成新的三个小三角形。

不然在外侧，则会与原来的三角形相连，形成两个新的三角形，并构成一个大三角形。

求排列数量，考虑 dp。

因为与三角形的三个顶点有密切关系，所以加入 dp 状态中。再加上一维表示已经转移了的点的个数，即设 $dp_{p1,p2,p3,k}$。

考虑如何判断一个点在三角形内。

当三个小三角形面积加起来等于大三角形时即为。

所以维护一个函数 $S$，用于计算三角形面积。

转移外侧的点可以随意，因为外面的点一定会成为新的大三角形的顶点之一，不会被算重。

转移内侧的点时发现，你无法确定一个点是否已经被加入进来了。

同时注意转移时不能将一个点转移多次，即选了一个点之后将不能再选这个点了。

所以，我们应当将三角形中点的数量 $cnt$ 先预处理出来，贡献即为 $dp_{p1,p2,p3,k+1}\times (cnt-k+3)$。

最后，如果将 $p1$，$p2$ 和 $p3$ 从小到大排序的话，可以优化一下常数。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef long double ld;
const int maxn=40+5;
const int mod=1e9+7;
int T=1,n,ans;
int f[maxn][maxn][maxn][maxn];
struct node
{
	int x,y;
};
node a[maxn];
ld dis(node a,node b)
{
	return sqrtl((a.x-b.x)*(a.x-b.x)+(a.y-b.y)*(a.y-b.y));
}
ld S(node A,node B,node C)
{
	ld a=dis(B,C),b=dis(A,C),c=dis(A,B);
	ld p=(a+b+c)*0.5;
	return sqrtl(p*(p-a)*(p-b)*(p-c));
}
bool check(ld x,ld y)
{
	return fabs(x-y)<1e-6;
}
int dfs(int p1,int p2,int p3,int k)
{
	if(k==n){
		return 1;
	}
	if(p1>p3){
		swap(p1,p3);
	}
	if(p2>p3){
		swap(p2,p3);
	}
	if(p1>p2){
		swap(p1,p2);
	}
	int &res=f[p1][p2][p3][k];
	if(res!=-1){
		return res;
	}
	res=0;
	int cnt=0;
	ld s=S(a[p1],a[p2],a[p3]);
	for(int i=1;i<=n;i++){
		if(i==p1||i==p2||i==p3){
			continue;
		}
		ld s1=S(a[i],a[p2],a[p3]),s2=S(a[i],a[p1],a[p3]),s3=S(a[i],a[p1],a[p2]);
		if(check(s,s1+s2+s3)){
			cnt++;
		}
		if(check(s1,s+s2+s3)){
			res=(res+dfs(i,p2,p3,k+1))%mod;
		}
		if(check(s2,s+s1+s3)){
			res=(res+dfs(i,p1,p3,k+1))%mod;
		}
		if(check(s3,s+s1+s2)){
			res=(res+dfs(i,p1,p2,k+1))%mod;
		}
	}
	if(cnt+3>k){
		res=(res+(ll)dfs(p1,p2,p3,k+1)*(cnt-k+3)%mod)%mod;
	}
	return res;
}
void solve()
{
	scanf("%d",&n);
	for(int i=1;i<=n;++i){
		scanf("%d%d",&a[i].x,&a[i].y);
	}
	memset(f,-1,sizeof(f));
	for(int p1=1;p1<=n;p1++){
		for(int p2=p1+1;p2<=n;p2++){
			for(int p3=p2+1;p3<=n;p3++){
				ans=(ans+dfs(p1,p2,p3,3))%mod;
			}
		}
	}
	printf("%lld\n",(ll)ans*6%mod);
}
signed main()
{
//	freopen("1.in","r",stdin);
//	freopen("1.out","w",stdout);
	//scanf("%lld",&T);
	while(T--){
		solve();
	}
	return 0;
}
//dyyyyds
```
