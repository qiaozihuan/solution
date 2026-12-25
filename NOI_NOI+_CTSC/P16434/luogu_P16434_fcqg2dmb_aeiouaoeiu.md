### Sub 1

考虑 $[1,1,\ldots,1]$，此时 $d$ 一定放在最后，暴力枚举前缀，并比较前缀和最后一个数的大小关系即可。

### Sub 2

考虑 $[1,2,3]$，则比较 $a_0+a_3$ 与 $a_1+a_2$ 即可。

### Sub 3

接近 $\log$ 级的 $N,K$ 提示我们考虑二进制。考虑 $[2^0,2^1,\ldots,2^{29}]$，显然有 $\sum_{i=1}^n 2^i=2^n-1<2^n$，$d$ 前面的前缀都满足这个性质，后面的前缀都不满足，于是从右往左扫，找到 $d$ 的位置，再继续往下扫，像倍增一样尝试加入 $2^i$ 即可。

### Sub 4

拜谢 @[Hukaidi8566](https://www.luogu.com.cn/user/817668)！这里给出他的赛时做法。

每次操作只会返回 $3$ 种结果，而 $3^7=2187$，与 $W$ 相差不大，这要求我们尽可能完全利用返回的结果。

于是考虑将序列分成三部分，三种返回结果分别表示保留其中某个部分。可以考虑三分，设当前已知 $d$ 位于区间 $[L,R]$，将这个区间分成三段，从左到右设为编号 $1,2,3$。

考虑 $1+3$ 的期望值，发现当 $d$ 在 $2$ 中时（实际上边界有一点区别，这里简化），$1+3$ 是一个定值 $x$，这可以等差数列求和得到，位于 $1$ 时比 $x$ 小，位于 $3$ 时比 $x$ 大。如果能把这个 $x$ 作为 $S_2$ 拿过来比较，再把 $1+3$ 作为 $S_1$，就做完了。

考虑如何配出来这个 $x$。注意到 $N$ 一定程度上大于 $2000$，可以考虑在后面多放若干个 $2000$ 凑到 $x$ 附近。现在问题是如何处理 $x<2000$。考虑再放 $2001\sim 2100$ 各一个，若 $S_2$ 放入一个 $2000+i$，$S_1$ 放入一个 $2000$，可以视作放入了一个 $i$。从 $2100$ 枚举到 $2001$，看看能不能放进去就可以了。这样显然能凑出所有的 $x<2000$。

很恶心的一点是，最开始不能用 $[1,3^7]$ 这个比较方便的区间，因为这时的 $x$ 需要消耗的 $2000$ 太多，还是放不下，$2200$ 也不行，所以得用 $[1,2000]$ 作初始区间，需要一些比较麻烦的边界处理。

:::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
int compare_tastiness(std::vector<int> S1, std::vector<int> S2);
std::vector<int> bake_cakes(int N, int W, int K) {
	vector<int> res;
	if(K==100){
		for(ll i=1;i<=100;i++) res.emplace_back(1);
	}else if(K==1){
		res.emplace_back(1);
		res.emplace_back(2);
		res.emplace_back(3);
	}else if(K==7){
		for(ll i=1;i<=2000;i++) res.emplace_back(i);
		for(ll i=1;i<=900;i++) res.emplace_back(2000);
		for(ll i=1;i<=100;i++) res.emplace_back(2000+i);
	}else{
		for(ll i=0;i<=29;i++) res.emplace_back(1<<i);
	}
    return res;
}
void GET(vector<int> &S,ll l,ll r){
	for(ll i=l;i<=r;i++) S.emplace_back(i-1);
}
void ADD(vector<int> &S1,vector<int> &S2,ll x){
	ll cur=2002;
	for(;x>=2000;x-=2000) S1.emplace_back(cur++);
	for(ll i=100;i>=1;i--){
		if(x-i>=0){
			x-=i;
			S1.emplace_back(2900+i);
			S2.emplace_back(cur++);
		}
	}
}
int find_tastiness(int m, int W, int K) {
	vector<int> S1,S2;
	if(K==100){
		S2.emplace_back(100);
		for(ll i=1;i<=100;i++){
			S1.emplace_back(i-1);
			if(compare_tastiness(S1,S2)==0) return i;
		}
		return W+1;
	}else if(K==1){
		S1.emplace_back(1);
		S1.emplace_back(2);
		S2.emplace_back(0);
		S2.emplace_back(3);
		ll r=compare_tastiness(S1,S2);
		if(r==-1) return 1;
		else if(r==0) return 2;
		else return 3;
	}else if(K==7){
		ll L=1,R=2000;
		for(ll len,x,y,r;K--;){
			S1.clear(),S2.clear();
			if(L==R) break;
			else if(R-L==1){
				GET(S1,L,R);
				ADD(S2,S1,L+R);
				r=compare_tastiness(S1,S2);
				if(r==0) return R;
				else return L;
			}
			len=(R-L+3)/3,x=L+len+1,y=L+len*2;
			GET(S1,L,x-1),GET(S1,y,R);
			ADD(S2,S1,(L+x-1)*(x-L)/2+(y+R-2)*(R-y+1)/2);
			r=compare_tastiness(S1,S2);
			if(r==0) L=x-1,R=y-1;
			else if(r==-1) R=x-2;
			else L=y;
		}
		return L;
	}else{
		ll res=0,tp=0,r;
		for(ll i=29;i>=1;i--){
			S1.clear(),S2.clear();
			for(ll j=0;j<i;j++) S1.emplace_back(j);
			S2.emplace_back(i);
			r=compare_tastiness(S1,S2);
			if(r==-1){tp=i; break;}
		}
		S1.clear(),S2.clear();
		S1.emplace_back(tp),S2.emplace_back(tp+1);
		res|=(1<<tp);
		for(ll j=tp-1;j>=0;j--){
			S1.emplace_back(j);
			r=compare_tastiness(S1,S2);
			if(r<=0) res|=(1<<j);
			else S1.pop_back();
			if(r==0) return res;
		}
		return res;
	}
}
```
:::
