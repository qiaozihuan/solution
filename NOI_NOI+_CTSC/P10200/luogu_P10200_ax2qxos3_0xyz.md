首先，有一个显然结论：对于任意 $a<b<c,\min(a\oplus b,b\oplus c,c\oplus a)=\min(a\oplus b,b\oplus c)$。要证明它，我们不妨去掉 $a,b,c$ 二进制表示下的最长相同前缀，得到 $a',b',c'$，此时任意两个数异或值不变，有 $\text{highbit}(a')\le\text{highbit}(b')\le\text{highbit}(c')$，然后讨论此时最高位的大小关系即可。

我们可以进而推出：$a_1\le a_2\le …\le a_k,\min\limits_{1\le i<j\le k}\{a_i\oplus a_j\}=\min\limits_{1\le i\le k-1}\{a_i\oplus a_{i+1}\}$。注意到我们不关心食材的使用顺序，所以可以在一开始将所有食材从小到大排序，对于两道菜都从小到大使用食材，此时我们只需要关心两道菜各自的最后一个食材是什么就可以了。

假设 $f_{i,j,l}$ 表示考虑前 $i$ 个食材，第一道菜最后使用的食材是 $j$，第二道菜最后使用的食材是 $l$，并且满足对于两道菜味道要求的方案数。

注意到第 $i$ 个食材一定属于两道菜之一，所以一个有用状态必定有 $j=i$ 或者 $l=i$。由于两道菜的味道最小值要求不同，我们假设 $f_{i,o,j}$ 表示考虑前 $i$ 个食材，第 $o$ 道菜最后使用的食材是 $i$，第 $3-o$ 道菜最后使用的食材是 $j$，并且满足对于两道菜味道要求的方案数。转移方程就是：

$$\begin{cases}f_{i,o,i-1}=\sum\limits_{a_j\oplus a_i\ge k_o} f_{i-1,3-o,j}\\f_{i,o,j}=f_{i-1,o,j}&a_{i-1}\oplus a_i\ge k_o\end{cases}$$

很明显，$f_{i,*,*}$ 只能从 $f_{i-1,*,*}$ 得到。所以 $i$ 这一维可以滚动，此时空间复杂度变为 $O(n)$。

32 分代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll _=2e5+5,mod=1e9+7;
ll n,k[2],s,a[_],f[2][_];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0); 
	cin>>n>>k[0]>>k[1];
	for(ll i=1;i<=n;i++)cin>>a[i];
	sort(a+1,a+n+1);
	f[0][0]=f[1][0]=1;
	for(ll i=2;i<=n;i++){
		for(ll j=i-2;~j;j--)
			for(ll o:{0,1})
				if(!j||(a[j]^a[i])>=k[o])f[o][i-1]=(f[o][i-1]+f[o^1][j])%mod;
		for(ll o:{0,1})
			if((a[i-1]^a[i])<k[o])for(ll j=i-2;~j;j--)f[o][j]=0;
	}
	for(ll o:{0,1})
		for(ll j=1;j<n;j++)s=(s+f[o][j])%mod;
	cout<<s<<'\n';
	return 0;
}
```

下式就是一个前缀赋值。对于上式，考虑什么样的 $x$ 满足 $x\oplus a_i\ge k_o$。不难发现我们在值域中抠掉 $x\oplus a_i<k_o$ 的 $x$ 对应区间，剩下的就是合法的 $x$ 了。所以我们想要快速求出 $0\oplus a_i,1\oplus a_i,2\oplus a_i,…,(k_o-1)\oplus a_i$ 的所有值域区间。考虑 $0\oplus y,1\oplus y,2\oplus y,…,(2^j-1)\oplus y$，$0,1,2,…,2^j-1$ 分别异或上 $y$，实际上是对 $y$ 的最低 $j$ 位进行等概率随机取反，其值域区间恰为 $[2^j\lfloor\frac{y}{2^j}\rfloor,2^j\lfloor\frac{y}{2^j}\rfloor+2^j-1]$。所以我们对 $k_o$ 进行二进制拆分，可以将 $a_i$ 转化成 $O(\log V)$ 个不同的 $y$，从而得到 $O(\log V)$ 个值域连续段。所以，上式实际上就是对于 $O(\log V)$ 个值域连续段求其区间和。用线段树维护，总时间复杂度 $O(n\log n\log V)$，空间复杂度 $O(n)$。

100 分代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll _=8e5+5,mod=1e9+7;
ll n,k[2],a[_],s[2][_],t[2][_];
ll qry(ll x,ll l,ll r,ll o,ll ql,ll qr){
	if(ql<=l&&r<=qr)return s[o][x];
	ll mid=l+r>>1,res=0;
	if(~t[o][x]){
		s[o][x<<1]=(mid-l+1)*t[o][x]%mod;
		s[o][x<<1|1]=(r-mid)*t[o][x]%mod;
		t[o][x<<1]=t[o][x<<1|1]=t[o][x];
		t[o][x]=-1;
	}
	if(ql<=mid)res=qry(x<<1,l,mid,o,ql,qr);
	if(qr>mid)res=(res+qry(x<<1|1,mid+1,r,o,ql,qr))%mod;
	return res;
}
void upd(ll x,ll l,ll r,ll o,ll ql,ll qr,ll v){
	if(ql<=l&&r<=qr){
		s[o][x]=v*(r-l+1)%mod;
		t[o][x]=v;
		return;
	}
	ll mid=l+r>>1;
	if(~t[o][x]){
		s[o][x<<1]=(mid-l+1)*t[o][x]%mod;
		s[o][x<<1|1]=(r-mid)*t[o][x]%mod;
		t[o][x<<1]=t[o][x<<1|1]=t[o][x];
		t[o][x]=-1;
	}
	if(ql<=mid)upd(x<<1,l,mid,o,ql,qr,v);
	if(qr>mid)upd(x<<1|1,mid+1,r,o,ql,qr,v);
	s[o][x]=(s[o][x<<1]+s[o][x<<1|1])%mod;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0); 
	cin>>n>>k[0]>>k[1];
	for(ll i=1;i<=n;i++)cin>>a[i];
	sort(a+1,a+n+1);
	for(ll i=1;i<=4*n;i++)t[0][i]=t[1][i]=-1;
	upd(1,0,n-1,1,0,0,1);upd(1,0,n-1,0,0,0,1);
	for(ll i=2;i<=n;i++){
		ll d[2];
		for(ll o:{0,1}){
			ll p=0,h=0;
			for(ll j=59;~j;j--)
				if((k[o]>>j)&1){
					ll q=(h^a[i])>>j,l,r;
					l=lower_bound(a+1,a+n+1,q<<j)-a;
					r=lower_bound(a+1,a+n+1,(q+1)<<j)-a-1;
					r=min(r,i-2);
					if(l<=r)p=(p+qry(1,0,n-1,o^1,l,r))%mod;
					h+=1ll<<j;
				}
			d[o]=(qry(1,0,n-1,o^1,0,n-1)-p+mod)%mod;
		}
		for(ll o:{0,1}){
			upd(1,0,n-1,o,i-1,i-1,d[o]);
			if((a[i-1]^a[i])<k[o])upd(1,0,n-1,o,0,i-2,0);
		}
	}
	cout<<(qry(1,0,n-1,0,1,n-1)+qry(1,0,n-1,1,1,n-1))%mod<<'\n';
	return 0;
}
```
