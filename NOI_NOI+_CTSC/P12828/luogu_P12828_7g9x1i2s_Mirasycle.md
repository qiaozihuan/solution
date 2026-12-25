不妨设 $y\ge x$，首先有不等式 $x\oplus y\ge y-x$，还有 $\gcd(x,y)=\gcd(x,y-x)\le y-x$，所以当 $x\oplus y=\gcd(x,y)$ 的时候，可以得到这个值为 $y-x$。

以上两个式子的取等条件分别为 $x\subset y$ 和 $y-x\mid x$，第二个条件可以得到 $ky=(k+1)x$。利用这个化简 $x^2\bmod (y^2-xy)$ 可以得到其就是 $\gcd(x,y)$。

$n$ 非常大难以入手，可以考虑直接枚举 $d=y-x=\gcd(x,y)$，再枚举 $d$ 的倍数 $kd$，这个时候可以得到 $x=kd,y=(k+1)d$，验证是否有 $kd \oplus (k+1)d=d$ 即可，统计 $k$ 的个数为 $c$。让答案累加上 $c\times d^2$ 即可。这样子可以得到 $50 \rm pts$。

注意到上一个做法，我们并没有利用到 $kd\subset (k+1)d$ 这个条件。记 $2^w$ 为 $>d$ 的最小 $2$ 的次幂数，不难发现上述条件的成立只与 $k$ 的前 $w$ 位有关，于是对于 $k\bmod 2^w$ 有周期，直接计算是 $O(m^2)$ 的，可以拿到 $80 \rm pts$。模拟赛考场上止步于此。

但是赛后伟大的字典序队长 & 韩国队长 & 省队P话队长 FS_NEO 告诉我们，这个 $O(m^2)$ 的做法其实是可以拿下满分的。因为我们打个表找到规律（一个周期内的答案是 $2$ 的次幂），就可以 $O(1)$ 计算一个完整周期内的答案，然后对于不足一个周期的部分直接枚举算。虽然理论复杂度还是 $O(m^2)$，但是之前是要完整枚举一个周期，而这次只要枚举不足一个周期的一部分，跑不满，所以可以冲过去。再次拜谢 FS_NEO 爆杀紫题。

现在讲述正解，赛场上我的 $kd\subset (k+1)d$ 还是有点难看了，其实这个就是 $d\subset (k+1)d$。

得到 $d\subset (k+1)d$ 之后，我们直接枚举 $(k+1)d \bmod 2^w$ 要求其为 $d$ 的超集。记 $k=\log_2m$，原本枚举两个二进制数是 $2^k\times 2^k=4^k$ 的（也就是 $m^2$），但是我们枚举所有二进制数的所有超集，之后复杂度变成了 $O(3^k)$ 的！

对于 $(k+1)d\bmod 2^w=z$ 的 $k$ 计数，通过 $y=(k+1)d$ 可以得到

$$\begin{cases}
y\equiv 0\pmod d\\
y\equiv z\pmod {2^w}
\end{cases}$$

使用 ExCRT 求解个数即可。时间复杂度 $O(m\log m+3^{\log m})$。


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn=1e5+10;
const int mod=1e9+7;
int n,m; int V(int x){ return x*x%mod; }
void exgcd(int a,int b,int& x,int& y){
	if(!b){ x=1; y=0; return ; }
	exgcd(b,a%b,y,x); y-=a/b*x;
}
void solve(){
	cin>>n>>m; int ans=0; m=min(n,m);
	ans=(ans-m*(m+1)*(2*m+1)/6%mod+mod)%mod;
	for(int d=1;d<=m;d++){
		int c=0,k=0;
		while((1<<k)<=d) k++;
		int full=(1<<k)-1,w=(1<<k);
		int nd=full^d,x,y;
		int D=__gcd(d,w),zw=w/D;
		exgcd(d/D,zw,x,y); x=(x%zw+zw)%zw; int P=d*zw;
		for(int s=nd;;s=(s-1)&nd){//y<=n
			int z=full^s; if(z%D){ if(!s) break; continue; }
			z/=D; int num=x*z%zw*d%P;
			if(n>=num) c=(c+(n-num)/P+1)%mod;
			if(!s) break;
		}
		ans=(ans+c*V(d))%mod;
	}
	cout<<ans<<endl;
}
signed main(){
	freopen("six.in","r",stdin);
	freopen("six.out","w",stdout);
	ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
	int T; cin>>T;
	while(T--) solve();
	return 0;
}
```
