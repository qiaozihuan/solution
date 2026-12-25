### 定义：

- 独立集：由两两互不相邻的顶点构成的集合。

- 导出子图：选择原图中若干个顶点，以及所有两端点都在这些顶点集中的边组成的子图。

### 思路：

首先有一个性质：

- 若图 $G$ 是一个有向无环图（DAG），则其的反图也是一个有向无环图（DAG）。

-----
**证明：**

若原图中有环 $a \to b \to c \to a$，进行翻转后只是变为了 $a \to c \to b \to a$。

则只有环才可以翻转成环，那么一个有向无环图（DAG）翻转后不会有环。

----

考虑到，若我们翻转了 $a$ 条边使得原图为有向无环图（DAG），利用上面的性质，将原图翻转另外的 $m-a$ 条边也会使得原图为有向无环图（DAG）。

所以在所有方案中，总能找到一种方案的反方案，两者总共翻转了 $m$ 条边，设翻转某些边使得成为有向无环图（DAG）的方案数为 $ans$，则我们要求 $ans \times \frac{m}{2}$。

因为 $n \le 18$，考虑状态压缩 DP。

令 $dp_S$ 表示点集为 $S$ 时其可翻转导出子图为有向无环图（DAG）的方案数。

因为当一个有向无环图（DAG）中添加一些全部出度为 $0$ 的点或全部入度为 $0$ 的点，原图还是一个有向无环图（DAG）。

那么考虑枚举 $S$ 的子集 $T$，且 $T$ 是一个独立集，因为 $T$ 中的点并不相邻，所以对于 $S-T$ 状态的导出子图添加上 $T$ 这些点并不会构成环。

令 $f(S)$ 表示状态 $S$ 的点集是否是独立集，则状态转移方程为：

$$dp_S = \sum_{T \subseteqq S} f(T) dp_{S-T}$$

容易发现，这个会算重，考虑使用容斥定理，因为是求并集，即容斥系数 $g(i)$ 要满足：

$$\sum_{i=1}^n C_n^i g(i) = 1$$

易得 $g(i)=(-1)^{i+1}$，则状态转移方程为：

$$dp_S = \sum_{T \subseteqq S} (-1)^{|T|+1}f(T) dp_{S-T}$$

时间复杂度为 $O(N \times 3^N + 2^n \times m)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=19,mod=998244353;
inline ll read(){
    ll x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')
          f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=(x<<1)+(x<<3)+(c^48);
        c=getchar();
    }
    return x*f;
}
inline void write(ll x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)
	  write(x/10);
	putchar(x%10+'0');
}
int n,m,ans;
int a[N*N],b[N*N];
int dp[1ll<<N],sum[1ll<<N];
bool f[1ll<<N];
int qpow(int a,int b){
	int ans=1;
	while(b){
		if(b&1ll)
		  ans=(1ll*ans*a)%mod;
		a=(1ll*a*a)%mod;
		b>>=1ll;
	}
	return ans;
}
int main(){
	dp[0]=1;
	n=read(),m=read();
	for(int i=1;i<=m;i++)
	  a[i]=read(),b[i]=read();
	for(int i=0;i<(1ll<<n);i++){
		for(int j=1;j<=n;j++)
		  if((i>>(j-1))&1ll)
		    sum[i]++;
		if(sum[i]&1ll)
		  sum[i]=1;
		else
		  sum[i]=mod-1;
		for(int j=1;j<=m;j++){
			if(((i>>(a[j]-1))&1ll)&&((i>>(b[j]-1))&1ll)){
				f[i]=1;
				break;
			}
		}
	}
	for(int i=1;i<(1ll<<n);i++)
	  for(int j=i;j;j=i&(j-1))
	    if(!f[j])
	      dp[i]=(dp[i]+1ll*dp[i^j]*sum[j]%mod+mod)%mod;
	ans=1ll*dp[(1ll<<n)-1]*qpow(2ll,mod-2)%mod*m%mod;
	write(ans);
	return 0;
}
```
