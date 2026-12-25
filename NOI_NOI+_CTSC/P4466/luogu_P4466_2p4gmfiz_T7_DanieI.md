$a+b \mid ab$ 是不好用的，我们尝试去改一下这个条件。

可以显然的转化出 $a+b \mid a(a+b)-ab$，则有 $a+b \mid a^2$，同理有 $a+b \mid b^2$。

有一个结论：若 $d \mid x$ 且 $d \mid y$，则 $d \mid \gcd(x,y)$。

则有 $a+b|\gcd(a^2,b^2)$，即 $a+b \mid \gcd(a,b)^2$。

但是 $\gcd(a,b)^2$ 也不是很好用，所以我们将其换成 $\frac{a}{\gcd(a,b)}+\frac{b}{\gcd(a,b)} \mid \gcd(a,b)$。

进行换元以提高可读性，令 $A=\frac{a}{\gcd(a,b)}$，$B=\frac{b}{\gcd(a,b)}$，$d=\gcd(a,b)$，即我们刚才就得到了 $A+B \mid d$。

设 $d=k(A+B)$，则 $b=dB=kB(A+B)$。

而 $b \le n$，则 $kB(A+B) \le n$，解得 $k \le \frac{n}{B(A+B)}$。

我们去枚举 $A,B$。

则答案为 $\sum\limits_{i=1}^n \sum\limits_{j=i+1}^n [\gcd(i,j)=1] \lfloor \frac{n}{j(i+j)} \rfloor$。

进行莫比乌斯反演，将式子化为 $\sum\limits_{i=1}^n \sum\limits_{j=i+1}^n \lfloor \frac{n}{j(i+j)} \rfloor \times \sum\limits_{D \mid \gcd(i,j)} \mu(D)$。

先去枚举 $D$，式子可以进一步化为 $\sum\limits_{D=1}^n \mu(D) \times \sum\limits_{i=1}^{\lfloor \frac{n}{D} \rfloor} \sum\limits_{j=i+1}^{\lfloor \frac{n}{D} \rfloor} \lfloor \frac{n}{D^2j(i+j)} \rfloor$。

而式子中存在 $\frac{n}{D^2}$ 的部分，所以 $D$ 的枚举上界就是 $\sqrt n$。

所以我们直接去枚举 $D$。

设 $m=\lfloor \frac{n}{D^2} \rfloor$，那么我们只需要处理 $\sum\limits_{i=1}^n \sum\limits_{j=i+1}^n \lfloor \frac{m}{j(i+j)} \rfloor$。

忽略掉 $i$，则这个式子中也有 $\frac{m}{j^2}$ 的形式，即 $j \le \sqrt m$。

我们再去枚举 $j$。

设 $q=\lfloor \frac{m}{j} \rfloor$，而 $i < j$。

所以我们要查询的就是 $\sum\limits_{i=1}^{j-1} \lfloor \frac{q}{i+j} \rfloor$。

直接把 $j$ 写进去，化为 $\sum\limits_{i=j+1}^{2 \times j-1} \lfloor \frac{q}{i} \rfloor$。

而这是可以直接 $O(\sqrt q)$ 整除分块的。

实现的时候注意一下细节，整除分块的时候要去判断 $2 \times j+1$ 是否超过了 $q$，防止出现除以 $0$ 的情况。

:::success[代码]
```cpp
//belong=数学(vviq82j8)
#include<bits/stdc++.h>
#define ll long long
using namespace std;

const int N=5e4+5;
bool isprime[N];
int prime[N],mu[N],tot;

inline void init(int n){
	mu[1]=1;isprime[1]=1;
	for(int i=2;i<=n;i++){
		if(!isprime[i]) prime[++tot]=i,mu[i]=-1;
		for(int j=1;j<=tot && i*prime[j]<=n;j++){
			isprime[i*prime[j]]=1;
			if(i%prime[j]==0) break;
			mu[i*prime[j]]=-mu[i];
		} 
	}
}

inline ll g(int q,int L,int R){
	ll res=0;
	for(int l=L,r;l<=R;l=r+1){
		r=min(R,q/(q/l));
		res+=1ll*(r-l+1)*(q/l);
	}
	return res;
}

inline ll f(int m){
	ll res=0;
	for(int j=1;j<=sqrt(m);j++)//枚举 j
		if(j+1<=m/j) res+=g(m/j,j+1,min(m/j,2*j-1));//q=m/j，下界为 i=1，即 j+1；上界为 i=j-1，即 2j-1
	return res;
}

signed main(){
	int n;cin>>n;init(5e4);ll ans=0;
	for(int D=1;D<=sqrt(n);D++)//枚举 D
		if(mu[D]!=0) ans+=mu[D]*f(n/D/D);//m=n/D^2
	cout<<ans;
	return 0;  
}
//ʕ´• ᴥ•̥`ʔ
```
:::
