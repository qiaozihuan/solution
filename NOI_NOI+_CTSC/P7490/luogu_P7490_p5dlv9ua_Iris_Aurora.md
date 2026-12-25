看官解看晕了，来写一篇详细的题解供后人理解。

我们不妨假设 $(a_2,…,a_n,0)$ 的 SG 值已知且为 $t$。

根据题意 $(a_1,a_2,\dots,a_n,0)$ 的后继状态有  $(a_1−1,a_2,\dots,a_n,0),(a_1−2,a_2,\dots,a_n,0),\cdots,(a_2,\dots,a_n,0)$，并且有 $(a_1,a_2,\dots,a_n,0)>(a_1−1,a_2,\dots,a_n,0)>(a_1−2,a_2,\dots,a_n,0)>\cdots >(1,a_2,\dots,a_n,0)$（后面的状态的后继集合是前面的状态的后继集合的真子集），然后 $(1,a_2,\dots,a_n,0)$ 的后继只有 $(a_2,\dots,a_n,0)$，所以这个状态的 SG 值为 $\mathrm{mex}(\{t\})$。

当 $t=0$ 时这个状态的 SG 值为 $1$，那么原状态 $(a_1,a_2,\dots,a_n,0)$ 的 SG 值显然为 $a_1$。

当 $t\not=0$ 时这个状态的 SG 值为 $0$：

若 $t\ge a_1$，有 $(a_1,a_2,\dots,a_n,0)=\mathrm{mex}(\{0,1,\dots,a_1-2,t\})=a_1-1$。

若 $t< a_1$，有 $(t+1,a_2,\dots,a_n,0)=\mathrm{mex}(\{0,1,\dots,(t+1)-2,t\})=t+1$，于是可以推出 $(a_1,a_2,\dots,a_n,0)=\mathrm{mex}(\{0,1,\dots,t,t+1,\dots,a_1-1\})=a_1$。

以此类推。

然后我们回到原题的分组方式，不妨设这一丛的蒲公英有 $x$ 朵：

$a_1=\lfloor\sigma x\rfloor \ge \lfloor\sigma(x−a_1)⌋=a_2$。

当 $a_1>a_2$ 时显然有 $t<a_1$，那么 $sg(x) = a_1$。

当 $a_1=a_2$ 时如果此时 $t=a_2$，那么 $sg(x) = a_1-1$，否则 $sg(x) = a_1$。

注意到 $a_i$ 单调不增，我们令 $len$ 表示 $a$ 序列最长相等前缀的长度（$a_1=a_2=\cdots =a_{len}$），则对于 $(a_{len},a_{len+1},\dots a_n,0),(a_{len-1},a_{len},\dots a_n,0),\cdots,(a_1,a_2,\dots,a_n,0)$，它们的 SG 值为 $a_1,a_1-1$ 交替（其中 $a_{len}=a_1$），那么我们只需要判断 $len$ 的奇偶性就可以知道 $sg(x)$ 的值，当 $len$ 为偶数时，$sg(x)=a_1-1$，否则 $sg(x)=a_1$。

那怎么求 $len$ 呢？发现 $len$ 满足 $\lfloor\sigma (x-len\times a_1)\rfloor<a_1$，那我们就可以求出 $len$ 的表达式进行 $\mathcal{O}(1)$ 计算，$len=\lfloor \frac{\sigma n}{(\sigma +1)a_1}\rfloor+1$。

于是我们得到了 $\mathcal{O}(1)$ 求得 $sg(x)$ 的方法。

我们求出整个局面的 SG 值 $Xor$,  $sg(x) \oplus Xor ≤⌊\sigma x⌋$，即其他堆总共的 SG 值的异或 $\le$ 先手选择这一丛蒲公英第一次能吹散的朵数，那么将有 $\frac{1}{(n-cnt)\lfloor\sigma x\rfloor}$ 的概率给后手留一个 SG 值异或为 $0$ 的局面（$cnt$ 为不能被选定的丛数，即只有一组的蒲公英丛数），将答案加上这个概率即可。

附上代码：

```cpp
#include<bits/stdc++.h>
#define FL(i,a,b) for(ll i=(a);i<=(b);i++)
#define FR(i,a,b) for(ll i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const ll MAXN = 3e5 + 10;
const __int128 mod = 20190816170251;
ll id,n,p,q,Xor=0,cnt=0,ans=0;
ll s[MAXN],sg[MAXN];
ll qpow(ll a,ll b){
	ll res=1;
	while(b){
		if(b&1) res=(__int128)res*a%mod;
		a=(__int128)a*a%mod;
		b>>=1;
	}
	return res;
}
ll SG(ll x){
	ll num=(__int128)x*p/q;
	if(!num) return 0;
	ll len=(__int128)x*p/(p+q)/num+1;
	if(len&1) return num;
	return num-1;
} 
signed main(){
	scanf("%lld%lld",&id,&n);
	FL(i,1,n) scanf("%lld",&s[i]);
	if(id==1) p=804737854124365016,q=1000000000000000000;
	else if(id==2) p=546410161513775458,q=1000000000000000000;
	else if(id==3) p=618033988749894848,q=1000000000000000000; 
	else scanf("%lld%lld",&p,&q);
	FL(i,1,n) sg[i]=SG(s[i]),Xor^=sg[i];
	if(!Xor) puts("0"),exit(0);
	FL(i,1,n){
		ll num=(__int128)s[i]*p/q;
		if(!num){
			cnt++;
			continue;
		}
		if((Xor^sg[i])<=num) ans=(ans+qpow(num,mod-2))%mod; 
	}
	ans=(__int128)ans*qpow(n-cnt,mod-2)%mod;
	printf("%lld\n",ans); 
}
```
