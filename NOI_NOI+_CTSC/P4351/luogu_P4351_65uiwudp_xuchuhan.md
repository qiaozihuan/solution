考虑换一种看待贡献的视角。递推式实际上就是转移路径，每一种路径会贡献一个权值。

首先如果不看每一步的 $+c$，那么最开始的 $(i,1)$ 就会贡献 $\dbinom{2n-i-2}{n-i}a^{n-1}b^{n-i}x$，因为一条路径向右走一步贡献 $\times a$，向下走一步贡献 $\times b$，总共要走 $n-1$ 步向右 $n-i$ 步向下，路径条数为 $\dbinom{2n-i-2}{n-i}$。这里 $-2$ 的原因是第一步必须向右走，所以钦定了一下。

同理最开始的 $(1,j)$ 会贡献 $\dbinom{2n-j-2}{n-j}a^{n-j}b^{n-1}x$。

然后考虑 $+c$ 的贡献。对于 $(i,j)$ 的 $+c$，其会贡献 $c\times a^{n-j}b^{n-i}\dbinom{2n-i-j}{n-i}$，理解方式也是类似的。

那么这一部分的贡献就是：

$$\text{ans}=c\sum_{i=2}^n\sum_{j=2}^n\binom{2n-i-j}{n-i}a^{n-j}b^{n-i}$$

化简一下：

$$\text{ans}=c\sum_{i=0}^{n-2}\sum_{j=0}^{n-2}\binom{i+j}{i}a^ib^j$$

你发现这个有点像二项式定理的式子啊，但是这样不直观，我们考虑把 $i+j$ 提出来重写一下式子。

设 $k=i+j$，那么 $k\in[0,2n-4]$，那么 $j=k-i\in[0,n-2]$ 且 $i\in[0,n-2]$，那么简单推一下，$i$ 的下界是 $\max(0,k-n+2)$，上界是 $\min(k,n-2)$。

$$\text{ans}=c\sum_{k=0}^{2n-4}\sum_{i=\max(0,k-n+2)}^{\min(k,n-2)}\binom{k}{i}a^ib^{k-i}$$

那么我们发现，如果 $k\le n-2$，那么式子等价于 $\sum_{i=0}^k\binom{k}{i}a^ib^{k-i}$ 就是二项式反演的标准形式，答案为 $(a+b)^k$。于是对于 $k\in[0,n-2]$ 我们可以直接计算，重点在于 $k>n-2$ 的那一部分，把它提出来：

$$c\sum_{k=n-1}^{2n-4}\sum_{i=k-n+2}^{n-2}\binom{k}{i}a^ib^{k-i}$$

设 $f_k=\sum_{i=k-n+2}^{n-2}\binom{k}{i}a^ib^{k-i}$，则答案是 $c\sum_{k=n-1}^{2n-4}f_k$。

这里有一个技巧是拆开组合数对 $f$ 做递推。具体的，我们知道：

$$\binom{k+1}{i}=\binom{k}{i-1}+\binom{k}{i}$$

我们把 $f_{k+1}$ 里面的 $\binom{k+1}{i}$ 拆成 $\binom{k}{i-1}+\binom{k}{i}$ 分开计算，你会发现形式和 $f_{k}$ 高度相似。具体的我们把 $\binom{k}{i}$ 的式子和 $f_k$ 列出来：

$$R_1=\sum_{i=(k+1)-n+2}^{n-2}\binom{k}{i}a^ib^{k+1-i}$$

$$f_k=\sum_{i=k-n+2}^{n-2}\binom{k}{i}a^ib^{k-i}$$

不难发现 $bf_k$ 和 $R_1$ 是基本相同的。只需要打上 $i=k-n+2$ 的补丁，即：

$$R_1=bf_K-\binom{k}{k-n+2}a^{k-n+2}b^{n-1}$$

同理推得：

$$R_2=af_k-\binom{k}{n-2}a^{n-1}b^{k-n+2}$$

那么递推式就出来了：

$$f_{k+1}=(a+b)f_k-\binom{k}{n-2}a^{n-1}b^{k-n+2}-\binom{k}{k-n+2}a^{k-n+2}b^{n-1}$$

这样可以线性计算 $f_k$，复杂度降至 $\mathcal{O(n)}$。拼合上前面几份贡献就做完了。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=4e5+5,mod=1e6+3;
int n,ans,A,B,C,fac[N],inv[N],pwa[N],pwb[N],f[N];
int fpow(int a,int b){
	int ans=1;
	while(b){
		if(b&1)ans=ans*a%mod;
		a=a*a%mod,b>>=1;
	}
	return ans;
}
int bi(int x,int y){
	if(x<y||x<0||y<0)return 0;
	return fac[x]*inv[y]%mod*inv[x-y]%mod;
}
signed main(){
	cin>>n>>A>>B>>C,fac[0]=inv[0]=pwa[0]=pwb[0]=1;
	for(int i=1;i<=N-5;i++)fac[i]=fac[i-1]*i%mod;
	inv[N-5]=fpow(fac[N-5],mod-2);
	for(int i=N-5;i>=1;i--)inv[i-1]=inv[i]*i%mod;
	for(int i=1;i<=N-5;i++)pwa[i]=pwa[i-1]*A%mod,pwb[i]=pwb[i-1]*B%mod;
	for(int i=1,x;i<=n;i++){
		cin>>x;
		if(i==1)continue;
		ans=(ans+bi(2*n-i-2,n-i)*pwa[n-1]%mod*pwb[n-i]%mod*x%mod)%mod;
	}
	for(int j=1,x;j<=n;j++){
		cin>>x;
		if(j==1)continue;
		ans=(ans+bi(2*n-j-2,n-j)*pwa[n-j]%mod*pwb[n-1]%mod*x%mod)%mod;
	}
	int tmp=1;
	for(int k=0;k<=n-2;k++)
		ans=(ans+C*tmp%mod)%mod,tmp=tmp*(A+B)%mod;
	for(int i=1;i<=n-2;i++)f[n-1]=(f[n-1]+bi(n-1,i)*pwa[i]%mod*pwb[n-1-i]%mod)%mod;
	for(int k=n-1;k<=2*n-5;k++)
		f[k+1]=((A+B)%mod*f[k]%mod-bi(k,n-2)*pwa[n-1]%mod*pwb[k-n+2]%mod-bi(k,k-n+2)*pwa[k-n+2]%mod*pwb[n-1]%mod+mod+mod)%mod;
	for(int k=n-1;k<=2*n-4;k++)ans=(ans+C*f[k]%mod)%mod;
	cout<<ans;
	return 0;
}
```
