# [P8915 [DMOI-R2] 回到过去](https://www.luogu.com.cn/problem/P8915)

## 分析

容易发现 $k$ 和 $t$ 都很小，尝试从这里入手。

正难则反，考虑对于 $k$ 的两种取值都求出不放置在障碍上的放置方案数，再减去不放在障碍上的有至少两个方格挨在一起的放置方案数就是答案。

推导到这一步其实不难，接下来就是暴力推式子了。

---

### ①不放置在障碍上的所有放置方案数

当 $k=2$ 时。

根据定义，显然有：

$$tot_2={n \times m - t \choose 2}$$

表示从 $n \times m$ 位置里选出 $2$ 个的方案数。

当 $k=3$ 时。

同理：

$$tot_3={n \times m - t \choose 3}$$

---

### ②不放置在障碍上的不合法放置方案数

当 $k=2$ 时。

如果没有障碍，该方案数相当于 $1 \times 2$ 的骨牌放置在 $n \times m$ 的棋盘上的方案数，易得为 $cnt_2=n(m-1)+m(n-1)$。

对于每一个障碍，其都会影响减少四联通的骨牌放置方案，但是有一些障碍在棋盘边缘，也有一些障碍挨在一起，暴力将 $cnt_2$ 减去 $4$ 会导致冗余的减法运算。

所以我们枚举每个障碍的四联通位置，对于棋盘边缘我们作特判，而对于障碍开一个 map 记录位置，如果当前障碍枚举到的含有该障碍的骨牌放置方案中某位置是之前输入的障碍，则该不合法放置方案已经被统计过。

如果都不是，方案数 $cnt_2$ 自减，因为此方案最先受当前障碍影响而失效。

当 $k=3$ 时。

可以是两个挨在一起再随便选一个，$cnt_2 \times (n \times m - t - 2)$。但是三个都挨在一起的时候这样计算会被算 $2$ 遍，所以还要做一个小容斥，减去多算的。

记三个都挨在一起的放置方案数为 $cnt_3$。

如果没有障碍，该方案数相当于 $L$ 形的放置方案数加上 $I$ 形的放置方案数，即 $cnt_3=n(m-2)+m(n-2)+4(n-1)(m-1)$，相当好理解。

对于每一个障碍，都有可能出现在 $6$ 种 $3$ 连通里的任意一个位置，即会有 $3 \times 6=18$ 种可能会影响的方案，一一枚举并且判断是否为逾越地图边缘或者之前被统计过的方案。如果不是，那么 $3$ 连通的方案数减少 $1$。

---

### ③求解答案

当 $k=2$ 时：

$$Ans_2=tot_2-cnt_2$$

当 $k=3$ 时：

$$Ans_3=tot_3-(cnt_2 \times (n \times m - t - 2)-cnt_3)$$


map 单次操作是 $O(\log n)$ 的，而 unordered_map 单次操作是 $O(1)$ 的，于是本题中我使用 unordered_map 来实现。

一定要**记得取模！**

## AC code

```cpp
#include<bits/stdc++.h>
#include<unordered_map>
#define ll long long
using namespace std;
const ll M=1e9+7;
unordered_map<ll,ll> mp;
int T;
ll n,m,k,t;
inline ll read(){
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-') f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}
	return x*f;
}
inline ll ksm(ll a,ll b){
	ll ans=1;
	while(b){
		if(b&1){
			ans=ans*a%M;
		}
		b>>=1;
		a=a*a%M;
	}
	return ans;
}
inline bool check(ll x,ll y){
	if(x<1||y<1||x>n||y>m||mp[x*M+y]) return 0;
	return 1;
}
int main(){
	ll inv2=ksm(2,M-2)%M;
	ll inv6=ksm(6,M-2)%M;
	T=read();
	while(T--){
		n=read(),m=read(),k=read(),t=read();
		mp.clear();
		ll tot=(n*m%M-t)%M;
		ll tot2=tot*(tot-1)%M*inv2;
		ll tot3=tot*(tot-1)%M*(tot-2)%M*inv6%M;
		ll cnt2=(n*(m-1)%M+m*(n-1)%M)%M;
		ll cnt3=(max(0ll,n-2)*m%M+max(0ll,m-2)*n%M+4*(n-1)*(m-1)%M)%M;
		for(register int i=1;i<=t;i++){
			int x,y;
			x=read(),y=read();
			//2连通 
			if(check(x-1,y)) cnt2--;
			if(check(x,y-1)) cnt2--;
			if(check(x,y+1)) cnt2--;
			if(check(x+1,y)) cnt2--;
			//3连通
			//障碍为 I 形边缘点 
			if(check(x+1,y)&&check(x+2,y)) cnt3--;
			if(check(x-1,y)&&check(x-2,y)) cnt3--;
			if(check(x,y+1)&&check(x,y+2)) cnt3--;
			if(check(x,y-1)&&check(x,y-2)) cnt3--;
			//障碍为 I 形关键点（中间点） 
			if(check(x,y+1)&&check(x-1,y+1)) cnt3--;
			if(check(x,y+1)&&check(x+1,y+1)) cnt3--;
			//障碍为 L 形边缘点 
			if(check(x+1,y)&&check(x+1,y+1)) cnt3--;
			if(check(x+1,y)&&check(x+1,y-1)) cnt3--;
			if(check(x-1,y)&&check(x-1,y+1)) cnt3--;
			if(check(x-1,y)&&check(x-1,y-1)) cnt3--;
			if(check(x,y-1)&&check(x-1,y-1)) cnt3--;
			if(check(x,y-1)&&check(x+1,y-1)) cnt3--;
			if(check(x+1,y)&&check(x-1,y)) cnt3--;
			if(check(x,y+1)&&check(x,y-1)) cnt3--;
			//障碍为 L 形关键点 
			if(check(x+1,y)&&check(x,y+1)) cnt3--;
			if(check(x+1,y)&&check(x,y-1)) cnt3--;
			if(check(x-1,y)&&check(x,y+1)) cnt3--;
			if(check(x-1,y)&&check(x,y-1)) cnt3--;
			mp[x*M+y]=1;
		}
		cnt2=(cnt2%M+M)%M;
		cnt3=(cnt3%M+M)%M;
		if(k==2) cout<<(tot2-cnt2+M)%M<<"\n";
		else cout<<(tot3-cnt2*max(0ll,tot-2)%M+cnt3+M)%M<<"\n"; 
	}
	return 0;
}
```
