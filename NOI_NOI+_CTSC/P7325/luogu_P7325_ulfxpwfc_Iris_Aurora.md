> $n$ 组询问，令 $F_0=a,F_1=b$。
>
> $\forall i\ge 2,F_i=(F_{i-1}+F_{i-2})\pmod m$。
>
> 求最小的 $p$ 使得 $F_{p}=0$，若不存在输出 $-1$。
>
> $1\le n,m\le 10^5,0\le a,b<m$。

关于 Fib 数列的两个性质：

- 令 $f_i$ 表示 Fib 数列的第 $i$ 项，$f_i$ 在模 $m$ 意义下有长度为 $\mathcal{O}(m)$ 的纯循环节。
- $\forall i>1,\gcd(f_i,f_{i-1})=1$。

$F_p=af_{p-1}+bf_p\equiv 0\pmod m$，那么有 $af_{p-1}\equiv -bf_p\pmod m$。

首先除掉 $d=\gcd(a,b,m)$，会得到 $a'f_{p-1}\equiv -b'f_p\pmod {m'}$。

发现模数 $m$ 固定，所以我们希望查表回答询问，即把询问有关的提到一边，询问无关的提到另一边。

我们想把 $b'$ 移到式子的左边，但是这要求 $b'$ 在 $\bmod m'$ 意义下有逆元，令 $d'=\gcd(b',m')$。

此时右式一定是 $d'$ 的倍数，那么我们要求 $a'f_{p-1}$ 是 $d'$ 的倍数，因为 $a'$ 和 $d'$ 互质，所以 $f_{p-1}$ 是 $d'$ 的倍数。

除掉 $d'$，得到 $a'\frac{f_{p-1}}{d'}\equiv -b''f_{p}\pmod{m''}\Rightarrow a'(-b'')^{-1}_{m''}\frac{f_{p-1}}{d'}\equiv f_{p}\pmod{m''}$。

现在我们希望把 $\frac{f_{p-1}}{d'}$ 移到式子的右边，因为 $f_{p-1}$ 和 $f_p$ 互质，所以 $\frac{f_{p-1}}{d'}$ 也和 $f_p$ 互质，令 $d''=\gcd(\frac{f_{p-1}}{d'},m'')$，如果 $d''\not=1$ 那么不合法（因为此时左式一定是 $d''$ 的倍数，那么推出 $f_p$ 也是 $d''$ 的倍数，与 $\frac{f_{p-1}}{d'}$ 和 $f_p$ 互质矛盾），所以 $\frac{f_{p-1}}{d'}$ 在 $\bmod m''$ 意义下一定有逆元，得到 $a'(-b'')^{-1}_{m''}\equiv f_p(\frac{f_{p-1}}{d'})^{-1}_{m''}\pmod {m''}$。

此时我们需要枚举 $d,d',p$，依旧无法接受，但是注意到 $d''=1$，所以我们在枚举 $d,p$ 之后 $d'$ 的取值确定，$d'=\gcd(f_{p-1},m')$，所以枚举总数变成 $m$ 的约数和，也就是 $\mathcal{O}(m\log \log m)$ 量级。

最终复杂度就还要乘上 map 的 $\log m$，单次询问是 $\mathcal{O}(\log m)$ 的，总时间复杂度 $\mathcal{O}((m\log \log m+n)\log m)$。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const int MAXN = 1e5 + 10;

struct Dat{
	int p,q,val;
	friend bool operator<(const Dat& p,const Dat& q){
		if(p.p!=q.p) return p.p<q.p;
		if(p.q!=q.q) return p.q<q.q;
		if(p.val!=q.val) return p.val<q.val;
		return 0;
	}
};

int n,m;
int f[MAXN*6];
map<Dat,int>mp;

void exgcd(int a,int b,int &x,int &y){
	if(!b){
		x=1,y=0;
		return ;
	}
	exgcd(b,a%b,y,x);
	y-=(a/b)*x;
}

int Get_inv(int a,int mod){
	int x,y;
	exgcd(a,mod,x,y);
	return (x%mod+mod)%mod;
}

int main(){
	scanf("%d%d",&n,&m);
	FL(d1,1,m-1){
		if(m%d1) continue;
		f[0]=0,f[1]=1;
		int p=1;
		while(p++){
			f[p]=(f[p-2]+f[p-1])%(m/d1);
			if(f[p-1]==0&&f[p]==1) break;
			if(f[p-1]==0||f[p]==0) continue;
			int d2=__gcd(f[p-1],m/d1);
			int val=1ll*f[p]*Get_inv(f[p-1]/d2,m/d1/d2)%(m/d1/d2);
			if(mp.find({d1,d2,val})==mp.end()) mp[{d1,d2,val}]=p;
		}
	}
	FL(i,1,n){
		int a,b;
		scanf("%d%d",&a,&b);
		if(!a){
			puts("0");
			continue;
		}
		if(!b){
			puts("1");
			continue;
		}
		b=(m-b)%m;
		int d1=__gcd(m,__gcd(a,b)),d2=__gcd(b/d1,m/d1);
		int val=1ll*(a/d1)*Get_inv(b/d1/d2,m/d1/d2)%(m/d1/d2);
		if(mp.count({d1,d2,val})) printf("%d\n",mp[{d1,d2,val}]);
		else puts("-1");
	}
}
```
