# Solution

简单题，但是我花了将近一个半小时才想+写+调完，怎么回事呢。

------

考虑这样一个过程——按照速度从小往大加入车。后加入的车不会对新加入的车产生影响，我们只需要考虑后加入的车被前面的车“堵住”的情况。所以这道题我们只需要保留比 $N$ 车严格慢的车即可。

有一个小 trick，是我在 24 冬令营的时候听到的（我把整道题的做法全忘了，但是记得这个 trick，怎么回事呢）——把所有车每公里用的时间减去 $X$，最后一起加上 $X \times len$，这样方便后面维护。

首先可以 $O(n^2 \log n)$ 处理出这些车的所有信息，即他们到达每个调度站的时间。

容易发现，询问中本质不同的初始时刻为 $O(nm)$ 的，即所有车可能的到达某一个调度站的时间加一。因此我们得到了一个 $O(nm^2 \log n)$ 的做法（对于每个特殊点直接暴力询问即可）。

考虑优化。发现如果考虑车“在 $t$ 进入调度站 $i$，$f(t)$ 到达调度站 $j$”，那么 $f_{i,j}(t)$ 应该是一个有 $O((j-i)n)$ 段的分段函数。相当于对 $f_{i,i}(t)$ 做一个复合。

而分段函数可以 $O(|A|+|B|)$ 的进行复合。我们刚才的暴力相当于依次符合，显然会比较慢。

考虑使用分治，符合 $[l,r]$ 的时候先复合 $[l,mid]$ 和 $[mid+1,r]$，再 $O((r-l+1) \times n)$ 合并即可。

询问的时候二分一下即可。

总体复杂度 $O(nm \log n)$，可以通过本题。

```cpp
#include<bits/stdc++.h>
#include"overtaking.h"
#define ll long long 
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1000+10;
int len,n,k,m,XX,w[MAXN],pos[MAXN];
ll t[MAXN][MAXN];
struct INFO {ll t,k,b;};
vector<INFO> ans;
vector<INFO> merge(vector<INFO> A,vector<INFO> B) {
	vector<ll> t;
	int pos1=0,pos2=0;
	while(pos1<A.size()&&pos2<B.size()) {
		if(A[pos1].t==B[pos2].t) t.push_back(A[pos1].t),pos1++,pos2++;
		else if(A[pos1].t<B[pos2].t) t.push_back(A[pos1].t),pos1++;
		else t.push_back(B[pos2].t),pos2++;
	}
	while(pos1<A.size()) t.push_back(A[pos1].t),pos1++;
	while(pos2<B.size()) t.push_back(B[pos2].t),pos2++;
	pos1=0,pos2=0;
	vector<INFO> ans;
	for(auto T:t) {
		while(pos1+1<A.size()&&A[pos1+1].t<=T) pos1++;
		ll mzx=T*A[pos1].k+A[pos1].b;
		while(pos2+1<B.size()&&B[pos2+1].t<=mzx) pos2++;
		ll nk=A[pos1].k*B[pos2].k;
		ll nb=A[pos1].b*B[pos2].k+B[pos2].b;
		ans.push_back({T,nk,nb});
	}
	return ans;
}
vector<INFO> solve(int l,int r) {
	if(l==r) {
		vector<INFO> res;
		map<ll,ll> mn;
		ffor(i,1,n) if(mn.count(t[i][l])) mn[t[i][l]]=min(mn[t[i][l]],t[i][l-1]);
		else mn[t[i][l]]=t[i][l-1];
		res.push_back({-1000000000000000000,1,0});
		ll lst=LONG_LONG_MAX;
		for(auto pr:mn) {
			if(lst+1<=pr.second) res.push_back({lst+1,1,0});
			res.push_back({pr.second+1,0,pr.first});
			lst=pr.first;
		}
		if(lst!=LONG_LONG_MAX) res.push_back({lst+1,1,0});
		return res;
	}
	int mid=(l+r>>1);
	return merge(solve(l,mid),solve(mid+1,r));
}
void init(int L,int N,vector<ll> T,vector<int> W,int X,int M,vector<int> S) {
	len=L,XX=X;
	ffor(i,0,N-1) if(W[i]>X) ++n,w[n]=W[i]-X,t[n][0]=T[i];
	m=M-1;
	ffor(i,1,m) pos[i]=S[i];
	ffor(i,1,m) {
		ffor(j,1,n) t[j][i]=t[j][i-1]+1ll*w[j]*(pos[i]-pos[i-1]);
		vector<pair<pair<ll,int>,int>> vc;
		ffor(j,1,n) vc.push_back({{t[j][i-1],w[j]},j});
		sort(vc.begin(),vc.end());
		ll mx=-LONG_LONG_MAX;
		for(auto pr:vc) {
			int id=pr.second;
			t[id][i]=max(t[id][i],mx),mx=t[id][i];
		}
	}
	ans=solve(1,m);
	return ;
}
ll arrival_time(ll y) {
	int res=-1,l=0,r=ans.size()-1;
	while(l<=r) {
		int mid=(l+r>>1);
		if(ans[mid].t<=y) res=mid,l=mid+1;
		else r=mid-1;	
	}
	return ans[res].k*y+ans[res].b+1ll*len*XX;
}

/*
显然只需要考虑那些比 N 车慢的车。
先 O(n^2 \log n) 处理出这些车的信息。
区间 (i,j) 的分段函数 f(t) 为：时刻 t 在 i 出现了一辆车，他在 t 时刻出来了。
由于具有单调性，所以合并的时候显然端点数求和。使用分治 + 双指针维护这件事情。
一个小技巧：先把所有斜率都减去 x，答案把 dis*x 加上去即可 
------
询问的时候随便二分一下即可。 
*/
```
