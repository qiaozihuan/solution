[题目传送门](https://www.luogu.com.cn/problem/P10269)。

考虑第一问，发现对于固定的 $k$，答案为：

$$\begin{aligned}\sum_{T\subseteq S\land \left|T\right|=k}[\gcd_{x\in T} x=1] &=\sum_{T\subseteq S\land \left|T\right|=k}\sum_{i \mid \gcd_{x\in T} x}\mu(i) \\&=\sum_{i=1}^v \mu(i) C_{cnt_i}^k\end{aligned}$$

其中 $S$ 表示这个团队，$cnt_i$ 表示 $i$ 的倍数的出现次数，$v$ 表示值域。

对于第二问，我们考虑容斥。我们发现，一个数能作为选出的数的最大公约数当且仅当选出的数都是它的倍数且不全为大于他的倍数的倍数。所以它的贡献将是 $C_{cnt_x}^k-C_{cnt_{2x}}^k-C_{cnt_{3x}}^k-C_{cnt_{5x}}^k+C_{cnt_{6x}}^k\dots$ 我们发现一个数 $z$ 会产生 $\mu(z)C_{cnt_{zx}}^k$ 的贡献。

所以此时的答案为：

$$\begin{aligned}\sum_{i=1}^v i\sum_{j=1}^{\lfloor\frac{v}{i}\rfloor}\mu(j)C_{cnt_{ij}}^k &= \sum_{i=1}^v C_{cnt_i}^k\sum_{j\mid i}\mu(j)\frac{i}{j}\end{aligned}$$

显然后面那个东西可以 $O(v \ln v)$ 预处理。

现在两个式子的瓶颈都在于对多测的处理。不过我们知道 $\sum cnt_i=\sum_{i=1}^n d(a_i)$，其中 $d(x)$ 表示 $x$ 的约数个数。通过某张经典的表格，我们可以知道 $d(x)$ 最大为 $240$，所以对于每个 $i$，直接 $O(cnt_i)$ 枚举算贡献即可。

但是不知道为什么这个做法被卡常了。

所以考虑优化。我们发现两个式子前半部分的答案只和 $cnt_i$ 有关。我们知道本质不同的 $cnt_i$ 的数量是根号级别的，所以考虑把它们存起来，每次询问暴力查询即可。理论复杂度好像更劣，但是可以过。

**code**
```cpp
#include <bits/stdc++.h>
#define ull unsigned long long
#define int long long
#define uint unsigned int
#define pii pair<int,int>
using namespace std;
inline int read(){
	int x=0;bool f=1;char c=getchar();
	while(c>'9'||c<'0'){if(c=='-')f=0;c=getchar();}
	while(c>='0'&&c<='9'){x=(x<<3)+(x<<1)+(c^48);c=getchar();}
	return f?x:-x;
}
int n,m,p,v,x,mu[1000005],s[1000005],prime[1000005],cntt,fac[200005],val[1000005],
ans1,inv[200005],a[200005],cnt[1000005],ans2,s2[1000005];
bitset<1000005> vis;
inline int Pow(int x,int y){
	int res=1;
	for(;y;y>>=1,x=1ll*x*x%p)
		if(y&1)
			res=1ll*res*x%p;
	return res;
}
vector<int> vt;
signed main(){
	int c=clock();
	n=read(),m=read(),p=read();
	for(int i=1;i<=n;i++)
		a[i]=read(),v=max(v,a[i]),cnt[a[i]]++;
	mu[1]=1;
	for(int i=2;i<=v;i++){
		if(!vis[i]) prime[++cntt]=i,mu[i]=-1;
		for(int j=1;j<=cntt&&prime[j]*i<=v;j++){
			vis[i*prime[j]]=1;
			if(i%prime[j]) mu[i*prime[j]]=-mu[i];
			else break;
		}
	}
	fac[0]=inv[0]=1;
	for(int i=1;i<=n;i++)
		fac[i]=1ll*fac[i-1]*i%p;
	inv[n]=Pow(fac[n],p-2);
	for(int i=n-1;i;i--)
		inv[i]=1ll*inv[i+1]*(i+1)%p;
	for(int i=1;i<=v;i++)
		for(int j=i+i;j<=v;j+=i)
			cnt[i]+=cnt[j];
	for(int i=1;i<=v;i++)
		for(int j=1;i*j<=v;j++)
			val[i*j]+=i*mu[j];
//	assert(1.0*(clock()-c)/CLOCKS_PER_SEC>5);
	for(int i=1;i<=v;i++)
		s[cnt[i]]=(s[cnt[i]]+mu[i]+p)%p,s2[cnt[i]]=(s2[cnt[i]]+val[i]+p)%p;
	for(int i=1;i<=n;i++)
		if(s[i]||s2[i])
			vt.push_back(i);
	sort(vt.begin(),vt.end());
	reverse(vt.begin(),vt.end());
	while(m--){
		x=read(),ans1=ans2=0;
		if(x>n){
			puts("0 0");
			continue;
		}
		for(int i=0;i<vt.size();i++)
			if(vt[i]>=x){
				ans1=ans1+1ll*s[vt[i]]*fac[vt[i]]%p*inv[vt[i]-x]%p*inv[x]%p,
				ans2=ans2+1ll*s2[vt[i]]*fac[vt[i]]%p*inv[vt[i]-x]%p*inv[x]%p;
				if(ans1>=p) ans1-=p;
				if(ans2>=p) ans2-=p;
			}
			else break;
		printf("%d %d\n",ans1,ans2);
	}
    return 0;
}
```
