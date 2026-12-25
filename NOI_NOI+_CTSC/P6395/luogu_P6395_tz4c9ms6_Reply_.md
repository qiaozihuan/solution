模拟赛打这道题直接被创飞了，看完题解后打算自己写篇题解方便理解，可能有点啰嗦。

考虑状态定义，显然无法直接以时间为下标来转移，那么就以当前吃过在场上 $i$ 家不同店铺所期望的时间来转移。

考虑对于 $f_i$，进行一次撤场后能够剩下的吃过的店铺数量为 $j$，那么概率为 $\dbinom{i}{j}p^{i-j}(1-p)^j$，然后在所有店铺中随机吃一个，能够吃到一个新的店铺的概率为 $\frac{n-j}{n}$，从 $f_{j+1}$ 转移而来，反之则是从 $f_j$ 转移，这样状态转移方程为：

$$f_i=1+ \sum\limits_{j=0}^i\dbinom{i}{j}p^{i-j}(1-p)^j(\frac{j}{n}f_j+\frac{n-j}{n}f_{j+1})$$

注意到，当 $j$ 枚举到 $i$ 时，$f_i$ 需要从 $f_{i+1}$ 转移而来，没法直接转移。

我们定义 $b_i = f_{i+1}-f_i$，那么将原式中的所有 $f$ 替代掉，方程变化为：

$$f_0+\sum\limits_{j=0}^{i-1}b_j=1+\sum\limits_{j=0}^{i}\dbinom{i}{j}p^{i-j}(1-p)^j(\frac{j}{n}\sum\limits_{k=0}^{j-1}b_k+\frac{n-j}{n}\sum\limits_{k=0}^jb_k+f_0)$$ 
右侧的 $f_0$ 提取出来，其系数为 $\sum\limits_{j=0}^{i}\dbinom{i}{j}p^{i-j}(1-p)^j$，即 $(1-p+p)^i$ 所以左右的 $f_0$ 就可以消掉，方程变化为：

$$\sum\limits_{j=0}^{i-1}b_j=1+\sum\limits_{j=0}^{i}\dbinom{i}{j}p^{i-j}(1-p)^j(\frac{j}{n}\sum\limits_{k=0}^{j-1}b_k+\frac{n-j}{n}\sum\limits_{k=0}^jb_k)$$

将 $b_i$ 提出来，整理得到：

$$(1-p)^i\frac{n-i}{n}b_i = \sum_{j=0}^{i-1}b_j-1-\sum_{j=0}^{i-1}\dbinom{i}{j}p^{i-j}(1-p)^j(\sum_{k=0}^{j-1}b_k+\frac{n-j}{n}b_j)-(1-p)^i\sum_{k=0}^{i-1}b_k$$

即：

$$b_i=\frac{\sum_{j=0}^{i-1}b_j-1-\sum_{j=0}^{i-1}\dbinom{i}{j}p^{i-j}(1-p)^j(\sum_{k=0}^{j-1}b_k+\frac{n-j}{n}b_j)-(1-p)^i\sum_{k=0}^{i-1}b_k}{(1-p)^i\times\frac{n-i}{n}}$$

再利用前缀和优化便可通过此题。

代码：
```cpp
#include<bits/stdc++.h>
#define int long long
#define R1 register
#define F(i,a,b) for(int i = (a);i<=(b);i++)
using namespace std;
inline int read(){R1 int x=0,t=1;R1 char ch=getchar();while(ch<'0'||ch>'9'){if(ch=='-') t=-1;ch=getchar();}while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}return x*t;}
const int N=2e5+10,mod=998244353;
inline int ksm(int w,int x)
{
	int ans=1;
	while(x){
		if(x&1){
			ans=(ans*w)%mod;
		}
		w=(w*w)%mod;
		x/=2;
	}
	return ans;
}
int n,a,bb,J[N],Ni[N],b[N],pre[N],f[N];
int C(int n,int m)
{
	if(m==0 || m==n) return 1;
	return J[n]*Ni[n-m]%mod*Ni[m]%mod;
}
signed main()
{
	n=read(),a=read(),bb=read();
	int p=a*ksm(bb,mod-2)%mod;
	J[0]=1;
	for(int i = 1;i<=n;i++) J[i]=(J[i-1]*i)%mod;
	Ni[n]=ksm(J[n],mod-2);
	for(int i = n-1;i>=1;i--) Ni[i]=(Ni[i+1]*(i+1))%mod;
	pre[0]=f[0]=mod-1;
	for(int i = 1;i<n;i++){
		int fm=ksm( (1-p+mod)%mod ,i)*(n-i)%mod*ksm(n, mod-2)%mod;
		fm = ksm(fm ,mod-2);
		int sum=0;
		for(int j = 0;j<i;j++){
			sum += C(i,j)*ksm(p, i-j)%mod * ksm((1-p+mod)%mod, j)%mod*(pre[j-1]+(n-j) * ksm(n, mod-2) %mod*f[j]%mod)%mod;
			sum=(sum+mod)%mod;		
		}
		sum=sum+ksm( (1-p+mod)%mod ,i)*pre[i-1]%mod;
		f[i]=(pre[i-1]-1-sum+mod)%mod;
		f[i]=(f[i]*fm)%mod;
		pre[i]=(pre[i-1]+f[i])%mod;
	}
	cout << (mod-pre[n-1])%mod << '\n';
	return 0;
}
/*

*/


```
