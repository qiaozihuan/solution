本入太蠢猪了，一篇题解都没看懂，故写笨做法，与其他题解似乎不太一样。

最终的序列形如若干个长度小于 $k$ 的连续段拼起来，所以考虑对着这个形态计数。

我们发现每种颜色本质相同，你只需要最终把每种颜色的所有连续段归并起来就行了。

于是分别处理每种颜色，记 $f_{i,j}$ 表示有 $i$ 个长度小于 $k$ 的连续段，总长度为 $j$ 的方案数，转移为

$$f_{i,j}=\sum_{t=j-k+1}^{j-1} f_{i-1,t}$$

这个直接前缀和优化做到 $O(n^2)$。

然后你会发现最终的归并会算重，原因是有可能同一种颜色的两个连续段被合并到一起了，这显然是不被允许的。

那么考虑容斥，最终归并的时候不好搞容斥系数，所以把系数挂到每一种颜色上。

我们需要对于每一种颜色 $i$ 求出 $g_{i,k}$ 表示“归并后 $a_i$ **恰好**被分为了 $k$ 个段”的方案数。而我们现在的 $f_{k,a_{i}}$ 表示的是“归并后 $a_i$ **至多**被分为了 $k$ 个段”，这里容斥（也可以通过看做“至多有多少个空隙”理解成二项式反演）即可。

最终的背包合并就考虑多重集排列数 $\frac{(\sum len)!}{\prod (len!)}$，$len$ 表示一种颜色被分为的段数。具体的，把分母贡献挂到 $g_{i,k}$ 上，最终求答案的时候乘上分子即可。

没解读的可以看代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=5005,mod=998244353;
int n,k,len,a[N],f[N][N],ff[N],g[N][N],h[N][N],A[N<<2],B[N<<2],ans;
inline int qpow(int b,int m){
	int ans=1;
	while(m){
		if(m&1) ans=ans*b%mod;
		b=b*b%mod,m>>=1;
	}
	return ans;
}
void init(){
	A[0]=B[0]=1;
	for(int i=1;i<(N<<2);i++) A[i]=A[i-1]*i%mod,B[i]=qpow(A[i],mod-2);
}
inline int C(int n,int m){
	return A[n]*B[m]%mod*B[n-m]%mod;
}
inline void add(int &x,int y){x+=y;if(x>=mod)x-=mod;}
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	init();
	cin>>n>>k;
	for(int i=1;i<=n;i++){
		cin>>a[i],len+=a[i];
		if(!a[i]) --n,--i;
	}
	f[0][0]=1;
	for(int i=0;i<=len;i++) ff[i]=1;
	for(int i=1;i<=len;i++){
		for(int j=i;j<=len;j++) f[i][j]=(ff[j-1]-(j-k<0?0:ff[j-k])+mod)%mod;
		ff[0]=0;
		for(int j=1;j<=len;j++) ff[j]=(ff[j-1]+f[i][j])%mod;
	}
	for(int t=1;t<=n;t++){
		for(int i=1;i<=a[t];i++){
			for(int j=i;j<=a[t];j++){
				add(g[t][i],f[j][a[t]]*((j-i)&1?mod-1:1)%mod*C(j-1,j-i)%mod);
			}//至多转恰好，这里系数是指j-1个空隙选j-i个合并
			g[t][i]=g[t][i]*B[i]%mod;
		}
	}
	h[0][0]=1;
	for(int i=1,s=0;i<=n;i++){
		s+=a[i];
		for(int j=1;j<=s;j++){
			for(int k=1;k<=min(a[i],j);k++){
				add(h[i][j],h[i-1][j-k]*g[i][k]%mod);
			}
		}
	}
	for(int i=0;i<=len;i++) add(ans,h[n][i]*A[i]%mod);
	cout<<ans;
	return 0;
}
```

好了题解结束，谢谢观看。
