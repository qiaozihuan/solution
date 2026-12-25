[题目](https://www.luogu.com.cn/problem/P4078)

~~不会只有我一开始连题意都看错了吧。~~

这道题真的很有趣啊。

首先考虑特殊的情况，如果我们从 $(i,1)$ 走到 $(i,m)$，那么就不能往上走了，于是可以分成左边界与上边界，左边界与右边界，右边界与下边界（可以画图理解一下）。

至于 $(1,j)$ 走到 $(n,j)$ 是同理的，可以转置一下再求。

而左边界与上边界，右边界与下边界也是同理的，翻转一下即可。

左边界与右边界是很好求的，现在就是要求左边界与上边界。

设 $f_{i,j}$ 表示到达 $(i,1)$ 前面最大列为 j 的最大收益。

设 $g_{i,j}$ 表示到达 $(1,j)$ 前面最大行为 i 的最大收益。

设 $dx_{i,x,y}=\sum_{j=x}^{y}a_{i,j}$，$dy_{j,x,y}=\sum_{i=x}^{y}a_{i,j}$。

可以得到转移。

$$
f_{i,j}= \max ({f_{i-1,j}+a_{i,1},f_{i,j-1},g_{i-1,j-1}+dy_{j,1,i}+dx_{i,1,j-1}})\\
g_{i,j}= \max ({g_{i,j-1}+a_{1,j},g_{i-1,j},f_{i-1,j-1}+dy_{j,1,i}+dx_{i,1,j-1}})\\
$$

然后考虑如何合并，首先一定得在左边界和右边界。

设 $cb_{i,0/1}$ 其中 $cb_{i,0}$ 表示走到 $(i,1)$ 的最大收益，$cb_{i,1}$ 表示走到 $(i,m)$ 的最大收益。

注意，这里还没有开始从左边界走到右边界，也要保证可以从左走到右。

$cb_{i,0}=f_{i,m}$（由定义得到）。

$cb_{i,1}$ 可以是从 $(1,j)$ 走到 $(i,j)$ 再走到 $(i,m)$，也可以从前面走到 $(i-1,m)$ 再走到 $(i,m)$。

于是可以求一个辅助数组 $x_{i,j}$ 表示 $(1,j+1)$ 走到 $(i,m)$ 的最大收益（注意这里偏移了一位）。

可以得到

$$
\begin{aligned}
x_{1,j}&=dx_{1,j+1,m}\quad i=1,j<m\\
x_{i,j}&= \max (x_{i-1,j}+a_{i,m},dy_{j+1,1,i}+dx_{i,j+2,m})\quad i>1,j< m\\
cb_{i,1}&=\max_{j<m} g_{i,j}+x_{i,j}
\end{aligned}
$$

接下来就是左边界右边界了，不过不需要另外存了，我们可以在第一次求出 $cb$ 数组时，在这基础上求，求完后直接与第二次拼接起来即可。

设 $ful_{i,0/1}$ 其中 $ful_{i,0}$ 表示走到 $(i,1)$ 的最大收益，$ful_{i,1}$ 表示走到 $(i,m)$ 的最大收益，但是这次是左右来回走了。

$$
ful_{i,0}= \max (cb_{i,0},ful_{i-1,0}+a_{i,1},ful_{i-1,1}+dx_{i,1,m})\\
ful_{i,1}= \max (cb_{i,1},ful_{i-1,1}+a_{i,m},ful_{i-1,0}+dx_{i,1,m})\\
$$

最后拼接一下就是答案了，具体看代码吧。

最后时间复杂度 $O(NM)$。

:::success[code]
```cpp
#include<bits/stdc++.h>
using ll = long long;
using i128 = __int128;
#define rep(i,l,r) for(int (i)=(l);(i)<=(r);++(i))
#define per(i,r,l) for(int (i)=(r);(i)>=(l);--(i))
using namespace std;
const int N=805;
const ll inf=(ll)1e18;
int n,m,a[N][N],b[N][N];
ll pr1[N][N],pr2[N][N];//(1,j)->(i,j)||(i,1)->(i,j)
ll f[N][N],g[N][N];//(i,1)||(1,j)
ll cb[2][N][2],x[N][N];//(i,1)||(i,m)
void calc1(int op){
	rep(i,1,n)rep(j,1,m) pr1[i][j]=pr1[i-1][j]+a[i][j],pr2[i][j]=pr2[i][j-1]+a[i][j];
	memset(f,-0x3f,sizeof f),memset(g,-0x3f,sizeof g);
	rep(i,1,n) f[i][1]=pr1[i][1];
	rep(j,1,m) g[1][j]=pr2[1][j];
	rep(i,1,n)
		rep(j,1,m)
			f[i][j]=max({f[i][j],f[i-1][j]+a[i][1],f[i][j-1],g[i-1][j-1]+pr1[i][j]+pr2[i][j]-a[i][j]}),
			g[i][j]=max({g[i][j],g[i][j-1]+a[1][j],g[i-1][j],f[i-1][j-1]+pr1[i][j]+pr2[i][j]-a[i][j]});
	rep(i,1,n)cb[op][i][0]=f[i][m];
	rep(j,1,m-1)x[1][j]=pr2[1][m]-pr2[1][j];
	rep(i,2,n)rep(j,1,m-1)x[i][j]=max(x[i-1][j]+a[i][m],(ll)pr1[i][j+1]+pr2[i][m]-pr2[i][j+1]);
	rep(i,1,n){
		cb[op][i][1]=-inf;
		rep(j,1,m-1) cb[op][i][1]=max(cb[op][i][1],g[i][j]+x[i][j]);
	}
}
ll ful[N][2];//left,right
ll calc2(){
	calc1(0);
	rep(i,1,n){
		ful[i][0]=cb[0][i][0];
		if(i^1) ful[i][0]=max({ful[i][0],ful[i-1][0]+a[i][1],ful[i-1][1]+pr2[i][m]});
		ful[i][1]=cb[0][i][1];
		if(i^1) ful[i][1]=max({ful[i][1],ful[i-1][1]+a[i][m],ful[i-1][0]+pr2[i][m]});
	}
	rep(i,1,n)rep(j,1,m) a[i][j]=b[n-i+1][m-j+1];
	calc1(1);
	
	ll mx=ful[n][1];
	rep(i,1,n-1) mx=max({mx,ful[i][0]+cb[1][n-i][1],ful[i][1]+cb[1][n-i][0]});
	return mx;
}
void solve(){
	cin>>n>>m;
	rep(i,1,n)rep(j,1,m)cin>>a[i][j],b[i][j]=a[i][j];
	ll ans=calc2();
	swap(n,m);rep(i,1,n)rep(j,1,m)a[i][j]=b[j][i];
	rep(i,1,n)rep(j,1,m)b[i][j]=a[i][j];
	ans=max(ans,calc2());
	cout<<ans<<'\n'; 
}
int main (){
	cin.tie(0)->ios::sync_with_stdio(false);
//	freopen("a.in","r",stdin);
//	freopen("a1.out","w",stdout);
	solve();
}


```
:::
