## 思路解析
先算第二个样例。

$1$ 号第一个出圈，得到 $K \equiv 1 \pmod {n}$；

$3$ 号第二个出圈，得到 $K \equiv 2 \pmod {n-1}$；

$4$ 号第三个出圈，得到 $K \equiv 1 \pmod {n-2}$；

$2$ 号第四个出圈，得到 $K \equiv 0 \pmod {n-3}$。

于是得到 $K$ 的最小值 $5$。

在计算过程中，我们使用的是出圈序列而非每个人出圈的时刻，在输入时先转化为出圈序列 $id[]$。

假设已经进行到了第 $i$ 轮，本轮出圈的人是 $id[i]$。不难发现，这一轮中 $id[i]$ 号报的数必定可以表示为 $x_i+y_i \times (n-i+1)$。

于是问题转换为解下面这个方程组：
$\begin{cases} 
K \equiv a_1 \pmod {n} \\
K \equiv a_2 \pmod {n-1} \\
\vdots \\
K \equiv a_i \pmod {n-i+1} \\
\vdots \\
K \equiv a_{n-1} \pmod {2} \\
K \equiv 0 \pmod {1}
\end{cases}$。

套用 exCRT 即可解决问题。

__注意__：

- 无解的判定：一次合并中出现无法被整除的情况。
- 特殊情况的处理：若合并结束后，得到的 $R$ 为 $0$，又因为 $K>0$，因此最小的 $K$ 为合并后的模数 $M$。

## 参考代码
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=29;
ll n;
ll rk[N],id[N];
ll bit[N];
ll mod[N],r[N];
ll LSB(ll i){
	return i&(-i);
}
void add(ll x,ll d){
	while(x<=n){
		bit[x]+=d;
		x+=LSB(x);
	}
}
ll psq(ll x){
	ll ans=0;
	while(x>0){
		ans+=bit[x];
		x-=LSB(x);
	}
	return ans;
}
void exGCD(ll a,ll b,ll&x,ll&y,ll&gcd){
	if(!b){
		x=1;
		y=0;
		gcd=a;
		return;
	}
	exGCD(b,a%b,y,x,gcd);
	y-=(a/b)*x;
}
ll exCRT(){
	ll M=mod[1],R=r[1];
	ll gcd,lcm,x,y,z;
	for(ll i=2;i<=n-1;i++){
		exGCD(M,mod[i],x,y,gcd);
		if((r[i]-R)%gcd){
			return -1;
		}
		lcm=M/gcd*mod[i];
		x*=(r[i]-R)/gcd;
		z=M*x+R;
		R=(z%lcm+lcm)%lcm;
		M=lcm;
	}
	if(!R){
		R=M;
	}
	return R;
}
int main(){
	cin>>n;
	for(ll i=1;i<=n;i++){
		cin>>rk[i];
		id[rk[i]]=i;
	}
	mod[1]=n;
	r[1]=id[1];
	for(ll i=1;i<=n;i++){
		bit[i]=LSB(i);
	}
	add(id[1],-1);
	for(ll i=2;i<=n-1;i++){
		mod[i]=mod[i-1]-1;
		r[i]=(psq(id[i])-psq(id[i-1]))%mod[i];
		if(r[i]<0){
			r[i]+=mod[i];
		}
		add(id[i],-1);
	}
	ll ans=exCRT();
	if(ans==-1){
		cout<<"NIE";
	}else{
		cout<<ans;
	}
	return 0;
}
```
