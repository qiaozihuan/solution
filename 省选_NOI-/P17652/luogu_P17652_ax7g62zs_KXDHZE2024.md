# 洛谷 P17652
## 题意简化
本题目的题意挺清晰的，理解题意的可以跳过这一部分内容。

给你 $n$ 个点，在这些点中选定 $1$ 个起点与 $s$ 个接收点，接收点在第一次听到声音后立即传播。在传播速度相同的情况下，使得在原点按照时间顺序依次听到了 $k$ 个不同时间段并且对于任何的时间段恰好都满足给出的数量条件。求选的方案数。
## 思路
1. 先考虑每一个点接受声音的最短时间的情况。会发现最短传播距离一定是起点到该点的距离。这一点很好证明。再设起点经过一点再到该点的距离一定大于等于起点到该点的距离，当且仅当这三个点在同一直线上时等号成立。若再经过更多的点，距离就会更远。同样也能用三角形的三边关系证明。
2. 再考虑如何满足这 $k$ 个时间段且每个时间段听到的声音数量。听到的声音一定是从这些点中的起点或接受点发出来的。在不同的时间段听到了多个声音是因为有多个点的传播距离相等而且存在不同距离的点。所以考虑枚举 $n$ 个起点后计算从起点到该点与该点到原点的距离之和后排序，就可以得到若干个距离相等的块。用一个数组统计这一些块的点的数量。
3. 就下来就能计数了。首先，起点一定离原点最近，依旧可以用三角形的三边关系证明。所以第一个块的元素应该重置为 $1$。因为只能选一个起点。考虑动态规划进行计数，$dp(i,j)$ 表示前面 $i$ 块中已经选定了 $j$ 个能发出声音的点的方案数。则 $dp(i,j)=dp(i-1,j)+dp(i-1,j-1) \times \binom{sum[i]}{c[j]}$。其中 $sum_i$ 表示第 $i$ 个块的点的个数。
4. 最后将 $dp(tot,k)$ 累加就是最终答案。
5. 初始化为 $dp(0,0)=1$。
## 注意事项
- 需要处理精度问题。
- 多测需要清空。
- 需要完整取模运算。
## AC Code
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=1005,M=15;
const long double tr=1.00000L,epx=1e-12L;
const ll MOD=1e9+7;
int t,n,k,b[N],tot;
ll dp[N][M],fac[N],inv[N],sum[N],ans;
long double dis[N],x[N],y[N];
inline void init(){
	fac[0]=1LL;
	for(int i=1;i<N;i++) fac[i]=fac[i-1]*(ll)i%MOD;
	ll a=fac[N-1],b=MOD-2LL,res=1LL;
	while(b){
		if(b&1LL) res=res*a%MOD;
		a=a*a%MOD;
		b>>=1LL;
	}
	inv[N-1]=res;
	for(int i=N-2;i>=0;i--) inv[i]=inv[i+1]*(ll)(i+1)%MOD;
}
inline ll c(int n,int m){
	if(n<0||m<0||n<m) return 0LL;
	return fac[n]*inv[m]%MOD*inv[n-m]%MOD;
}
int main(){
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	init();
	cin>>t;
	while(t--){
		cin>>n>>k;
		for(int i=1;i<=n;i++){
			cin>>x[i];
			x[i]*=tr;
		}
		for(int i=1;i<=n;i++){
			cin>>y[i];
			y[i]*=tr;
		}
		for(int i=1;i<=k;i++) cin>>b[i];
		ans=0LL;
		for(int i=1;i<=n;i++){
			for(int j=1;j<=n;j++) dis[j]=sqrtl((x[j]-x[i])*(x[j]-x[i])+(y[j]-y[i])*(y[j]-y[i]))+sqrtl(x[j]*x[j]+y[j]*y[j]);
			sort(dis+1,dis+1+n);
			tot=1;
			for(int j=2;j<=n;j++){
				if(dis[j]-dis[j-1]<=epx) sum[tot]++;
				else{
					tot++;
					sum[tot]=1;
				}
			}
            sum[1]=1;
			for(int j=0;j<=tot;j++){
				for(int l=0;l<=min(j,k);l++) dp[j][l]=0LL;
			}
			dp[0][0]=1LL;
			for(int j=1;j<=tot;j++){
				for(int l=1;l<=min(j,k);l++){
					dp[j][l]=dp[j-1][l];
					if(l){
						dp[j][l]+=dp[j-1][l-1]*c(sum[j],b[l])%MOD;
						if(dp[j][l]>=MOD) dp[j][l]-=MOD;
					}
				}
			}
			ans+=dp[tot][k];
			if(ans>=MOD) ans-=MOD;
		}
		cout<<ans<<'\n';
	}
	return 0;
}
```
