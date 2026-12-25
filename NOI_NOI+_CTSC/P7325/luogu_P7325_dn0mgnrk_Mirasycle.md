> 前置知识：同余式的除法
> 
> 对于 $a\equiv b\pmod p$ 的同余式，当 $a\bot p$ 的时候可以直接使用乘法逆元。但是不互质的时候，乘法逆元不成立，更一般的情况是，我们可以同时除以 $\gcd(a,p)$，注意 $a,b,p$ 都要除以这个数。根据同余的性质有 $\gcd(a,p)=\gcd(b,p)$（辗转相除可证），所以 $\gcd(a,p)\mid b$ 是必然存在的，且新的 $a',b',p'$ 互质。

可以手动模拟观察一下，记题中序列为 $G$，$F_1=1,F_2=1$ 的斐波那契数列为 $F$。那么 $G_n=aF_{n-1}+bF_n$。

这一步的好处在于，把原来前两项不固定的数列变成了一个固定的数列。原来题目中会给出 $n$ 个数列，很难在 $\log$ 或者 $\sqrt n$ 的时间内处理。而现在我们只需要处理 $1$ 个数列了，有结论：斐波那契数列在模 $m$ 的意义下有 $O(m)$ 的循环节。

那么 $G_n\equiv 0\pmod m$，就等价于 $aF_{n-1}\equiv -bF_{n}\pmod m$。

令 $b\to -b$，可以得到 $aF_{n-1}\equiv bF_{n}\pmod m$。如果此时 $m$ 是质数的话，直接预处理 $\dfrac{F_n}{F_{n-1}}$ 的逆元即可。

本题中由于 $m$ 不一定是质数，所以可以运用同余式除法的知识。先对于 $a,b,m$ 统一处理一下。在同余式两边同时除以 $d=\gcd(a,b,m)$，那么就转化为 

$$\frac{a}{d}F_{n-1}\equiv\frac{b}{d}F_n\pmod{\frac{m}{d}}$$

这个时候要小心，之前是单纯 $a\equiv b\pmod m$ 的情况，所以有 $\gcd(a,p)=\gcd(b,p)$，保证除过之后就互质了，现在多了 $F$ 这一项就不满足了。因此令 $d'=\gcd(\frac{b}{d},\frac{m}{d})$，再做一次除法。

根据斐波那契数列的性质，$\gcd(F_n,F_{n-1})=1$，可以得到 $d'\mid F_{n-1}$。所以再次都除以 $d'$ 后 $\dfrac{b}{dd'}$ 与 $\dfrac{m}{dd'}$ 互质。故 

$$\dfrac{a}{d}\dfrac{F_{n-1}}{d'}(\dfrac{b}{dd'})^{-1}\equiv F_n\pmod {\dfrac{m}{dd'}}$$

还是同样的方法，我们希望把 $F_{n-1}$ 放过去。根据同余的性质，同余式左右两侧和模数的 $\gcd$ 相等，可以进一步推得 $\gcd(\dfrac{F_{n-1}}{d},\dfrac{m}{dd'})|F_n$，又因为 $\gcd(F_{n-1},F_n)=1$，可以得到那个 $\gcd$ 为 $1$。所以互质情况下直接除过去就行了。

$$\dfrac{a}{d}(\dfrac{b}{dd'})^{-1}\equiv F_n(\dfrac{F_{n-1}}{d'})^{-1}\pmod{\dfrac{m}{dd'}}$$

对于给定 $a,b,m$，我们可以求出 $d,d'$，所以只需要提前保存三元组 $(d,d',F_n(\dfrac{F_{n-1}}{d'})^{-1}\pmod{\dfrac{m}{dd'}})$ 即可。

直接枚举所有三元组会爆，可以考虑先枚举 $d$，然后 $d'=\gcd(\dfrac{m}{d},F_{n-1})$，注意到这是与 $\frac{m}{d}$ 有关的式子，所以我们只需要枚举对于模 $\frac{m}{d}$ 意义下的 $F$ 即可。复杂度是 $m$ 的约数和，这个数字是 $O(m\log\log m)$ 级别的。

所以总的时间复杂度就是 $O(m\log\log m+n\log m)$。


```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define mkp make_pair
using namespace std;
typedef long long ll;
const int maxn=1e5+10;
pair<int,pair<int,int> > node(int x,int y,int z){ return mkp(x,mkp(y,z)); }
int q,m,f[maxn*6]; map<pair<int,pair<int,int> >,int> mp;
void exgcd(int a,int b,int& x,int& y){
	if(!b){ x=1; y=0; return ; }
	exgcd(b,a%b,y,x); y-=a/b*x;
}
int inv(int num,int mod){ int x0,y0; exgcd(num,mod,x0,y0); return (x0%mod+mod)%mod; }
void init(){
	for(int d=1;d<m;d++){
		if(m%d) continue; int mod=m/d;
		for(int p=2;;p++){
			f[p]=(f[p-1]+f[p-2])%mod;
			if(f[p-1]==0&&f[p]==1) break;
			if(!f[p-1]||!f[p]) continue;
			int dd=__gcd(mod,f[p-1]),val=1ll*f[p]*inv(f[p-1]/dd,mod/dd)%(mod/dd);
			if(mp.find(node(d,dd,val))==mp.end()) mp[node(d,dd,val)]=p;
			else mp[node(d,dd,val)]=min(mp[node(d,dd,val)],p);
		}
	}
}
int main(){
	ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
	cin>>q>>m; f[0]=0; f[1]=1; init();
	for(int i=1;i<=q;i++){
		int a,b,mm=m; cin>>a>>b;
		if(!a){ cout<<"0\n"; continue; }
		if(!b){ cout<<"1\n"; continue; }
		b=(-b+m)%m; int d=__gcd(__gcd(a,b),m); a/=d; b/=d; mm/=d;
		int dd=__gcd(b,mm); b/=dd; mm/=dd; int val=1ll*a*inv(b,mm)%mm;
		if(mp.find(node(d,dd,val))!=mp.end()) cout<<mp[node(d,dd,val)]<<"\n";
		else cout<<"-1\n";
	}
	return 0;
}
```
