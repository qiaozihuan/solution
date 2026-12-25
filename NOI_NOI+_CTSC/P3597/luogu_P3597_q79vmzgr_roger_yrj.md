## P3597 [POI2015] WYC

### 题意

给定一个有向图，求第 $k$ 小的路径长度。

### 题解

注意到 $k$ 非常的大，很容易想到矩阵快速幂优化。

如果边权都为 $1$，这题就很容易了，直接写个矩阵优化 Floyd 计数。

注意到边权最大只有 $3$，我们考虑拆点。

我们考虑下面这张图：

![](https://cdn.luogu.com.cn/upload/image_hosting/00l7nwg9.png)

我们将每个点拆成 $3$ 个点，转化成下面这张图：

![](https://cdn.luogu.com.cn/upload/image_hosting/acm32geh.png)

你会发现，原图中 $u$ 到 $v$ 的边的长度等于新图中 $u-0$ 到 $v-0$ 的距离。

为了方便统计答案，我们建超级源点和超级汇点，然后直接矩阵优化 Floyd 即可。

### 代码

```cpp
#include<bits/stdc++.h>
#define ld long double
#define P(x,y) (x+(y)*n)
#define ll long long
using namespace std;
const int N=210;
int n,m;ld k;
struct mat{
	ld t[N][N];
}A,B,mt[100];
mat operator*(mat x,mat y){
	mat ret;
	for(int i=0;i<=3*n+1;i++){
		for(int j=0;j<=3*n+1;j++){
			ret.t[i][j]=0;
			for(int k=0;k<=3*n+1;k++){
				ret.t[i][j]=ret.t[i][j]+x.t[i][k]*y.t[k][j];
			}
		}
	}
	return ret;
}
int main(){
	cin>>n>>m>>k;
	for(int i=1;i<=n;i++)B.t[P(i,2)][P(i,1)]=B.t[P(i,1)][P(i,0)]=B.t[P(i,0)][0]=1;
	for(int i=1,u,v,w;i<=m;i++){
		cin>>u>>v>>w;
		B.t[u][P(v,w-1)]++;
	}B.t[0][0]=1;
	for(int i=1;i<=n;i++)A.t[3*n+1][i]=1;
	ll ans=0;
	mt[0]=B;
	int i=1;
	for(;;i++){
		if(i>60){
			cout<<"-1";
			return 0; 
		}
		mt[i]=mt[i-1]*mt[i-1];
		mat tmp=A*mt[i];
		if(tmp.t[3*n+1][0]-n>=k)break;
	}
	for(;i>=0;i--){
		mat tmp=A*mt[i];
		if(tmp.t[3*n+1][0]-n<k)A=tmp,ans|=(1ll<<i);
	}
	cout<<ans;
}
```
