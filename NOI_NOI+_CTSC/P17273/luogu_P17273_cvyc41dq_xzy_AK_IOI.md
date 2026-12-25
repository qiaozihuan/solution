写不出平凡题了。

#### 思路分析

对于 $K>2$，取 $a_1,a_K$ 转化为 $K=2$ 时的问题。

一个比较好的想法是把一边给限制住然后另一边开始缩，不妨考虑数列的性质，考虑根据可达性将其分为四类，即左是否能到右和右是否能到左。

对于一个 $(l,r)$ 对，若其中存在均不可达的点对，直接特判，为方便，我们将均可达点对用一个区间来表示，则连接区间的有两种，一种为左达右，一种为右达左，分别记为 $>$ 和 $<$，则如果两点之间的区间形态不为 $>...>><<...<$，直接特判即可，否则继续讨论。


我们发现如果 $l$ 和 $r$ 均是通过 $\max$ 或均是 $\min$ 走到内部的，则说明我们可以先一直查一个，然后往里缩了继续查另一个，以此类推。

否则继续讨论，我们发现当 $l$ 往外走是一个 $>$，或者 $r$ 往外走是一个 $<$，那么可以通过限制一边来先动另一边以达到目的，否则的话形态就形如 $<l>...>><<...<r>$，$l$ 所在区间为 $[l_1,r_1]$，$r$ 所在区间为 $[l_2,r_2]$，那么如果左边往里走到之后右边还没出去或者右边往里走到之后左边还没出去依然是有解的，否则无解，而判断直接用长度即可。

这样子复杂度是 $\mathcal{O}(n+q\log n)$，瓶颈在于二分。


#### 完整代码

给出了传统形式的代码。


```
#include<bits/stdc++.h>
using namespace std;
//#include "guess.h"
#define int long long
#define lli long long
#define db long double
#define ull unsigned long long
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define G(x,k,b) (x*k+b)
#define mes(a,b) memset(a,b,sizeof a)
#define ui unsigned int
const int N=1e6+10;
const int M=32;
const int inf=1e15;
const int mod=998244353;
const int M2=1e9+7;
int n,m,k;
int a[N];
int num[N];
bool l[N],r[N];
int nxt[N];
int lst[N];
int s[N];
vector<int>lpos,rpos;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>m;
	F(i,1,n) cin>>a[i],a[i]++;
	F(i,1,n){
		if (a[i]>a[i-1] && a[i]>a[i+1]){
		}
		else if (a[i-1]<a[i+1] && a[i]<a[i+1]) r[i]=1;
		else l[i]=1;
	}
	a[0]=a[n+1]=n+1;
	F(i,1,n){
		if (a[i]<a[i-1] && a[i]<a[i+1]){
		}
		else if (a[i-1]>a[i+1] && a[i]>a[i+1]) r[i]=1;
		else l[i]=1;
	}
	F(i,1,n-1){
		if (!r[i] && !l[i+1]) s[i]=s[i-1]+1;
		else s[i]=s[i-1];
	}
	int np=1;
	F(i,1,n-1){
		if (!r[i] || !l[i+1]) lpos.pu(np),rpos.pu(i),np=i+1;
	}
	lpos.pu(np),rpos.pu(n);
	nxt[n]=n+1;
	R(i,n-1,1){
		if (l[i+1] && !r[i]) nxt[i]=i;
		else nxt[i]=nxt[i+1];
	}
//	lst[1]=1;
	F(i,1,n){
		if (r[i-1] && !l[i]) lst[i]=i;
		else lst[i]=lst[i-1]; 
	} 
	F(lp,1,m){
		cin>>k;
		F(i,1,k) cin>>num[i],num[i]++;
		int ql=num[1],qr=num[k];
		if (s[qr-1]-s[ql-1]>0){
			cout<<0;
			continue;
		}
		int bell=upper_bound(lpos.begin(),lpos.end(),ql)-lpos.begin()-1;
		int belr=rpos[bell];
		bell=lpos[bell];
		int belL=upper_bound(lpos.begin(),lpos.end(),qr)-lpos.begin()-1;
		int belR=rpos[belL];
		belL=lpos[belL];
		if (nxt[ql]>=qr || lst[qr]<=ql){
			cout<<1;
			continue;
		}
		if (lst[qr]<=nxt[ql]){
			if (!r[belR] || !l[bell]) cout<<1;
			else{
				if (a[belr]>a[belr+1] && a[belL]>a[belL-1]){
					cout<<1;
				}
				else if (a[belr]<a[belr+1] && a[belL]<a[belL-1]) cout<<1;
				else{
					if (qr-belL+1<ql-bell+1 || belr-ql+1<belR-qr+1) cout<<1;
					else{
						cout<<0;
					}
				}
			}
		}
		else{
			cout<<0;
		}
	}
	return 0;
}
```
