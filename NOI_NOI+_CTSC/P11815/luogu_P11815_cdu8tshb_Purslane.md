# Solution

注意到 $f(x) = \dbinom{x}{2}$ 是凸的，所以我们有结论：

必定存在一个点 $(x_0,y_0)$，使得所有能住在 $(x_0,y_0)$ 的动物都住在了 $(x_0,y_0)$。（反证法容易证明。）

如果你只观察到了这个，那你能得到一个 $O(V^6)$ 的 DP：每次还没有定居的动物一定形如——其不喜欢的地方包含了当前的一个矩形，所以直接暴力维护这个矩形的四个边界以及目前获得的代价。 ~~太好了，是多项式复杂度暴力，我们有救了。~~

假设我们已经放了一个点，剩下的所有动物不喜欢区域已经包含了这个点。所以可以证明——如果一个动物**不喜欢区域的并不是全集，那么一定不包含某一个角。**（反证法容易证明。）

所以下一次操作一定是将一个定居点放在某一个角。

而剩下的所有的动物一定都可以聚集到另一个角。

所以这道题和 DP 没有关系，因为决策太固定了，可以直接枚举。使用二维前缀和预处理一些东西，复杂度 $O(V^2)$。

```cpp
#include<bits/stdc++.h>
#define int long long 
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e5+10,MAXM=1e3+10;
int n,x,y,ans,xl[MAXN],xr[MAXN],yl[MAXN],yr[MAXN],c[MAXN],tot;
int pre1[MAXM][MAXM],pre2[MAXM][MAXM];
int f(int x) {return x*(x-1)/2;}
void solve(int cx,int cy,int ncx,int ncy) {
	memset(pre1,0,sizeof(pre1)),memset(pre2,0,sizeof(pre2));
	int ot=0;
	ffor(i,1,n) {
		pre1[xl[i]][yl[i]]+=c[i];
		pre1[xr[i]+1][yl[i]]-=c[i];
		pre1[xl[i]][yr[i]+1]-=c[i];
		pre1[xr[i]+1][yr[i]+1]+=c[i];	
		if(xl[i]<=cx&&cx<=xr[i]&&yl[i]<=cy&&cy<=yr[i]) {
			ot+=c[i];
			pre2[xl[i]][yl[i]]+=c[i];
			pre2[xr[i]+1][yl[i]]-=c[i];
			pre2[xl[i]][yr[i]+1]-=c[i];
			pre2[xr[i]+1][yr[i]+1]+=c[i];	
		}
	}
	ffor(i,1,x) ffor(j,1,y) pre1[i][j]=pre1[i-1][j]+pre1[i][j-1]+pre1[i][j]-pre1[i-1][j-1];
	ffor(i,1,x) ffor(j,1,y) pre2[i][j]=pre2[i-1][j]+pre2[i][j-1]+pre2[i][j]-pre2[i-1][j-1];
	ffor(i,1,x) ffor(j,1,y) ans=max(ans,f(tot-pre1[i][j])+f(pre2[i][j])+f(pre1[i][j]-pre2[i][j]));
	return ;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>x>>y;
	ffor(i,1,n) cin>>xl[i]>>yl[i]>>xr[i]>>yr[i]>>c[i],tot+=c[i];
	solve(1,1,x,y),solve(x,1,1,y),solve(x,y,1,1),solve(1,y,x,1);
	cout<<ans;
	return 0;
}
```
