每当用决策单调性水紫/黑的时候就很开心。


### 破环成链

```
	for(int st=1;st<=n;st++){
		for(int i=1;i<=n;i++){
			r1[i]=a[(st+i-2)%n+1];
		}
        ...
    }
```
### 预处理数组求区间 $[l,r]$ 的门在 $l$

定义 $s_{l,r}$ 为区间 $[l,r]$ 中在 $l$ 处放门所需代价，需要用前缀和。

设 $p_{0,i}$ 为前 $i$ 个房间的牛的数量前缀和；  
设 $p_{1,i}$ 为前 $i$ 个房间的牛的数量乘距离和；

则 $s_{l,r}=p_{1,r}-p_{1,l-1}-l\cdot (p_{0,r}-p_{0,l-1})$。

```
		for(int i=1;i<=n;i++){
			p0[i]=p0[i-1]+r1[i];
			p1[i]=p1[i-1]+i*r1[i];
		}
		for(int l=1;l<=n;l++){
			for(int r=l;r<=n;r++){
				s[l][r]=p1[r]-p1[l-1]-l*(p0[r]-p0[l-1]);
			}
		}
```

含义：算出每个的数量乘距离再减去对于每头牛的距离。

### 动态规划

$dp_{i,j}$ 表示在前 $i$ 个房间用 $j$ 个门，

$$dp[i][j]=\min_{pos \le i}\{dp[pos-1][j-1]+s[pos][i]\}$$

- 初始化 $dp_{0,0}=0,dp_{1\sim n,1\sim k}$ 等于无穷大；
- 最终答案 $dp_{n,k}$。


初始化：

```
		for(int i=0;i<=n;i++){
			for(int j=0;j<=k;j++){
				dp[i][j]=INF;
			}
		}
		dp[0][0]=0;
		for(int j=1;j<=k;j++){
			solve(j,1,n,1,n);
		}
		ans=min(ans,dp[n][k]);
```

### 决策单调性优化

发现当房间门数不变，房间个数增大时，最优放门的位置单调不降。

普通单调决策性即可。

```
void solve(ll j,ll l,ll r,ll optl,ll optr){
	if(l>r)return ;
	ll mid=l+(r-l)/2;
	ll xb;ll mina=INF;
	ll R=min(mid,optr);
	for(int pos=optl;pos<=R;pos++){
		if(dp[pos-1][j-1]>=INF/2)continue;
		ll t=dp[pos-1][j-1]+s[pos][mid];
		if(t<mina){
			xb=pos;
			mina=t;
		}
	}
	dp[mid][j]=mina;
	solve(j,l,mid-1,optl,xb);
	solve(j,mid+1,r,xb,optr);
}
```

### 代码（纯享版）
```
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll INF=1000000000000000000;
ll n,k;
ll s[1005][1005];
ll dp[1005][14];
ll a[1005];
ll r1[1005];
ll p0[1005],p1[1005];
ll ans=INF;
void solve(ll j,ll l,ll r,ll optl,ll optr){
	if(l>r)return ;
	ll mid=l+(r-l)/2;
	ll xb;ll mina=INF;
	ll R=min(mid,optr);
	for(int pos=optl;pos<=R;pos++){
		if(dp[pos-1][j-1]>=INF/2)continue;
		ll t=dp[pos-1][j-1]+s[pos][mid];
		if(t<mina){
			xb=pos;
			mina=t;
		}
	}
	dp[mid][j]=mina;
	solve(j,l,mid-1,optl,xb);
	solve(j,mid+1,r,xb,optr);
}
int main(){
	cin>>n>>k;
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	for(int st=1;st<=n;st++){
		for(int i=1;i<=n;i++){
			r1[i]=a[(st+i-2)%n+1];
		}
		for(int i=1;i<=n;i++){
			p0[i]=p0[i-1]+r1[i];
			p1[i]=p1[i-1]+i*r1[i];
		}
		for(int l=1;l<=n;l++){
			for(int r=l;r<=n;r++){
				s[l][r]=p1[r]-p1[l-1]-l*(p0[r]-p0[l-1]);
			}
		}
		for(int i=0;i<=n;i++){
			for(int j=0;j<=k;j++){
				dp[i][j]=INF;
			}
		}
		dp[0][0]=0;
		for(int j=1;j<=k;j++){
			solve(j,1,n,1,n);
		}
		ans=min(ans,dp[n][k]);
	}
	cout<<ans<<endl;
    return 0;
}
```

- `solve(j,1,n,1,n);` 用 `solve(j,j,n,j,n);` 也可。
- 注意（题目输入）变量 $r$ 和区间 $r$ 名字冲突，故（输入）$r$ 用 $r_1$。


[AC记录](https://www.luogu.com.cn/record/294190021)。

#### JS 后人


- 添加边界：`if(l>r)return ;`；
- 初始值：`ans=INF`；
- 等等很多；
- 可能：判断是否不可达时 `dp[pos-1][j-1]>=INF/2`；
