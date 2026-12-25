考虑每个格子对答案的贡献：从该格子出发，向下走贡献乘 $b$，向右走贡献乘 $a$。故若某格到终点要向右走 $i$ 步，向下走 $j$ 步，则对答案贡献系数是：$a^ib^j\operatorname{C}_{i+j}^i$。对于单个格子，这个系数可以预处理后 $O(1)$ 计算。

除了第一行第一列外，其它格子的初始贡献均为 $c$，因此先钦定所有格子初始贡献为 $c$，最后 $O(n)$ 减掉第一行第一列的贡献，根据 $l$ 和 $t$ 重新计算第一行第一列的贡献即可。此时题目转化为快速计算所有格子贡献系数和。

画出贡献系数表：
![](https://cdn.luogu.com.cn/upload/image_hosting/zg8cnxq6.png)
系数表可分为两部分：
1. 右下角红色部分：是一个完整的杨辉三角，故一行（从右上到左下的斜行）和为 $a+b$ 的次方，直接预处理后 $O(n)$ 计算。
2. 左上角绿色部分：每一行是杨辉三角从中间截取一段。这种的行和难以使用一个表达式表示，因此尝试从最右下的行和推到最左上的行和。

令 $f_i$ 表示从右下到左上第 $i$ 行的和。上一行每个数都可以向上或向左转移到这一行（贡献 $a+b$），除了两端的数：左下端的数不能向左转移，右上端的数不能向上转移，把这两个不合法的转移减掉即可。

![](https://cdn.luogu.com.cn/upload/image_hosting/1xdecsye.png)

故有：$f_i=(a+b)f_{i-1}-a^nb^i\operatorname{C}_{n-1+i-1}^{i-1}-a^ib^n\operatorname{C}_{n-1+i-1}^{i-1}$，$f_0=(a+b)^{n-1}$。

:::success[code]
```
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int N=2000005,mod=1e6+3;
int n,a,b,c,d[N],e[N],fac[N],ifac[N],pa[N],pb[N],pab[N],sum,f[N],g[N],h[N];
inline int C(int n,int m){
	if(n<0||m<0||n<m)return 0;
	return fac[n]*ifac[n-m]%mod*ifac[m]%mod;
}
inline int calc(int x,int y){
	return pa[x]*pb[y]%mod*C(x+y,x)%mod;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>a>>b>>c;
	swap(a,b);
	for(int i=1;i<=n;i++)cin>>d[i];
	for(int i=1;i<=n;i++)cin>>e[i];
	ifac[1]=1;
	for(int i=2;i<=2000000;i++)ifac[i]=(mod-mod/i)*ifac[mod%i]%mod;
	pa[0]=pb[0]=pab[0]=fac[0]=1;
	for(int i=1;i<=2000000;i++)pa[i]=pa[i-1]*a%mod,pb[i]=pb[i-1]*b%mod,pab[i]=pab[i-1]*(a+b)%mod,fac[i]=fac[i-1]*i%mod;
	ifac[0]=1;
	for(int i=1;i<=2000000;i++)(ifac[i]*=ifac[i-1])%=mod; // 各种预处理
	for(int i=2;i<=n;i++)(sum+=d[i]*calc(n-i,n-2)%mod*b%mod)%=mod;
	for(int i=2;i<=n;i++)(sum+=e[i]*calc(n-2,n-i)%mod*a%mod)%=mod; // 算出第一行第一列贡献
	for(int i=0;i<n;i++)(sum+=pab[i]*c%mod)%=mod; // 右下部分
	if(a&&b){
		f[0]=pab[n-1]; // 左上部分
		g[0]=pa[n-1];
		h[0]=pb[n-1];
		for(int i=1;i<n;i++){
			f[i]=((f[i-1]*(a+b)%mod+mod-g[i-1]*a%mod*C(n-1+i-1,i-1)%mod)%mod+mod-h[i-1]*b%mod*C(n-1+i-1,i-1)%mod)%mod;
			g[i]=g[i-1]*b%mod;
			h[i]=h[i-1]*a%mod;
			(sum+=f[i]*c%mod)%=mod;
		}
	}
	for(int i=1;i<=n;i++)(sum+=(mod-c)*calc(n-1,n-i)%mod%mod)%=mod; // 更改第一行第一列贡献
	for(int i=2;i<=n;i++)(sum+=(mod-c)*calc(n-i,n-1)%mod%mod)%=mod;
	cout<<sum;
	return 0;
}

```
:::
