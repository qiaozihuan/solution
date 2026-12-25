写篇题解加深印象。

首先先考虑**无标号有根树**的计数。显然设 $f_{i,0/1/2}$ 表示大小为 $i$ 的根节点颜色分别为红、蓝、黄的方案数，直接用 $f$ 进行转移还需要记录根的度数，所以我们再记 $g_{i,j}$ 表示 $j$ 棵树，总大小为 $i$ 的方案数。为了转移黄色点，我们还需要记 $h_{i,j}$ 为 $j$ 棵树，总大小为 $i$ 且这几棵树的树根颜色**均不为黄色**，那么 $f_{i,1}=\sum\limits_{j=0}^2 g_{i-1,j}$，$f_{i,2}=\sum\limits_{j=0}^2 h_{i-1,j}$，$f_{i,0}=f_{i,1}+g_{i-1,3}$，这里 $\text{度数}-1$ 是因为根还有父亲。

接下来考虑转移 $g_{i,j}$ 与 $h_{i,j}$，这两者转移类似，所以这里只推导 $h_{i,j}$ 的情况。因为对于单次转移而言，比之前的变化是有了单棵子树为 $i$ 的情况，所以我们枚举新增 $k$ 棵大小为 $i$ 的子树，因为无标号，所以只需要考虑从大小为 $i$ 的子树的方案中选出 $k$ 种的**组合**，即 ${f_{i,0}+f_{i,1}} \choose k$，注意，这里可以选重复的方案，故我们通过添加 $k-1$ 种方案刻画，即 ${f_{i,0}+f_{i,1}+k-1} \choose k$，于是对于 $i \le p$ 有 $h_{p,j}=\sum\limits_{k=1}^j h_{p-ki,j-k}{{f_{i,0}+f_{i,1}+k-1} \choose k}$。具体实现上，我们需要把这个组合数拆开，变成 $x_k={{f_{i,0}+f_{i,1}+k-1} \choose k}=\prod \frac{f_{i,0}+f_{i,1}+k}{k}=\frac{f_{i,0}+f_{i,1}+k}{k} x_{k-1}$，在每次计算完 $f_{i,j}$ 后计算一次即可，这样以上部分的总时间复杂度为 $O(n^2)$。

现在我们需要求得是 **无标号无根树**，根据套路我们**钦定重心**为根，因为它的每棵子树大小小于 $\lfloor \frac{n}{2} \rfloor$，这相当于取重心来代表整棵树，这时候我们同 $f_{i,j}$ 的转移方法，先枚举重心的度数，对于每种度数有红点的 $g_{i,j}$，蓝点的 $g_{i,j}$ 和黄点的 $h_{i,j}$ 三种情况，度数为 $4$ 的只有红点的情况，相加就是答案。

但这时也会注意到，重心可能有两个，即有一些方案会被计算两次。存在这样的情况的充要条件是 $2 \mid n$，对于这样的情况，我们取重心之间的那条边，答案减去选出两棵大小为 $\frac{n}{2}$ 的树的方案即可。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define maxn 3005
#define ll long long
#define frp freopen
#define fio(in,out) frp(in,"r",stdin),frp(out,"w",stdout)
inline void bug(){cout<<endl;}
template<typename TS,typename ... T>
inline void bug(TS p,T ... x){cout<<p<<" ";bug(x...);}
template<class T>
inline T Read()
{
	T res=0,f=1;char c;
	for(;(c=getchar())<'0' || c>'9';c=='-'?f=-f:0);
	while(c>='0' && c<='9')res=(res<<3)+(res<<1)+(c^48),c=getchar();
	return res*f;
}
#define read() Read<int>()
int n,p,f[maxn][3],g[maxn][5],h[maxn][4],inv[6],x[5],ans;
int main()
{
	int i,j,k,m,w;
	n=read(),p=read();inv[1]=1;
	for(i=2;i<=5;++i)inv[i]=1ll*inv[p%i]*(p-p/i)%p;
	g[0][0]=h[0][0]=x[0]=1;
	for(m=1;m<=n/2;++m)
	{
		for(i=0;i<=2;++i)
			f[m][1]=(f[m][1]+g[m-1][i])%p,f[m][2]=(f[m][2]+h[m-1][i])%p;
		f[m][0]=(f[m][1]+g[m-1][3])%p;
		w=(f[m][0]+f[m][1])%p;
		for(i=1;i<=3;++i)x[i]=x[i-1]*(w+i-1ll)%p*inv[i]%p;
		for(j=3;j;--j)for(i=n;i>=m;--i)
			for(k=1;k<=j&&k*m<=i;++k)
				h[i][j]=(h[i][j]+1ll*h[i-k*m][j-k]*x[k]%p)%p;
		w=(w+f[m][2])%p;
		for(i=1;i<=4;++i)x[i]=x[i-1]*(w+i-1ll)%p*inv[i]%p;
		for(j=4;j;--j)for(i=n;i>=m;--i)
			for(k=1;k<=j&&k*m<=i;++k)
				g[i][j]=(g[i][j]+1ll*g[i-k*m][j-k]*x[k]%p)%p;
	}
	for(i=0;i<=3;++i)
		ans=((ans+2ll*g[n-1][i]%p)%p+h[n-1][i])%p;
	ans=(ans+g[n-1][4])%p;
	if(~n&1)
	{
		w=(f[n/2][0]+f[n/2][1])%p;
		w=(w*(w-1ll)/2%p+1ll*w*f[n/2][2]%p)%p;
		ans=(ans-w+p)%p;
	}
	printf("%d",ans);
	return 0;
}
```

我也是看了其他题解才会的，琢磨了挺久的，我把我自己阅读时一些不理解的地方写了下，代码可能和其他题解比较像。
