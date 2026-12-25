## 思路分析:
定义 $f_{i,j}$ 表示 $(1,1)\sim(i,j)$ 最大收益，首先有一个显然的转移方程：
$$f_{i,j}=\max^{p\le i,q\le j}f_{p,q}-(i-p)^2-(j-q)^2+w_{i,j}$$
只有 $n$ 个有效状态，时间复杂度 $O(n^2)$。但是 $n$ 达到了 $2\times 10^5$，这显然不可接受，但似乎 $O(m^2)$ 是可接受的，考虑优化。

注意到，转移的有效位置只有 $m$ 个，即每列中最下方的点。假设我们从 $(x_1,y)$ 和 $(x_2,y)$ 转移到 $(i,j)$，其中 $x_1<x_2$，显然从 $(x_2,j)$ 转移更优。一方面，多获得了一个 $w$；另一方面，消耗从 $(i-x_1)^2+(j-y)^2$ 变成了 $(x_2-x_1)^2+(i-x_2)^2+(j-y)^2$，有 $(a+b)^2\ge a^2+b^2$。

所以我们简化状态为 $f_i$ 表示从 $(1,1)$ 走到第 $i$ 列最下面的点的最大收益，$p_i$ 这个点的横坐标，表示有如下转移方程：

$$f_i=\max^{j\le i,p_j\le p_i}f_j-(i-j)^2-(p_i-p_j)^2+w_{p_i,i}$$

我们从上往下扫，所有的 $p_i$ 都是一样的常数了，直接预处理 $d_j=p_i-p_j$。此时转移方程可以斜率优化，如果从 $j$ 转移比从 $k$ 优（$j<k$），有：
$$f_j-(i-j)^2-d_j^2>f_k-(i-k)^2-d_k^2$$
$$f_j+2\times i\times j-j^2-d_j^2>f_k+2\times i\times k-k^2-d_k^2$$
$$2\times i\times (j-k)>-f_j+f_k+j^2-k^2+d_j^2-d_k^2$$
$$\frac{-f_j+f_k+j^2-k^2+d_j^2-d_k^2<2}{j-k}>2\times i$$

直接单调队列，$i$ 单调性显然，时间复杂度 $O(m^2)$。

特别要注意的是：$p$ 和 $d$ 的更新必须再 $f$ 后，因为可能在列内转移！
## AC Code:
```cpp
#include<bits/stdc++.h>
#define int long long
#define ld long double
using namespace std;
const int N=1e3+10;
int n,m,w[N][N],p[N],d[N],q[N],f[N];
ld K(int j,int k){
	if(j==k)return -1e15;
	return (f[k]-f[j]+j*j-k*k+d[j]*d[j]-d[k]*d[k])*1.0/(j-k);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1,x,y,z;i<=n;i++)
		cin>>x>>y>>z,w[x][y]=z;
	f[1]=w[1][1],p[1]=1,w[1][1]=0;
	for(int i=1;i<=m;i++){
		int l=1,r=0;
		for(int j=1;j<=m;j++){
			if(p[j]){
				d[j]=i-p[j];
				while(l<r&&K(q[r-1],q[r])>=K(q[r],j))r--;
				q[++r]=j;
			}
			if(w[i][j]){
				while(l<r&&K(q[l],q[l+1])<=2*j)l++;
				int t=q[l];
				f[j]=f[t]-d[t]*d[t]-(t-j)*(t-j)+w[i][j];
				p[j]=i,d[j]=0;
				while(l<r&&K(q[r-1],q[r])>=K(q[r],j))r--;
				q[++r]=j;
			}
		}
	}
	cout<<f[m];
	return 0;
}
```
完结撒花！！！
