省流：成功拿下最劣解，可能肘赢三个老哥（？）

![](https://cdn.luogu.com.cn/upload/image_hosting/deji2h9s.webp)

### 题意简述

给定 $n$ 个点 $(i,h_i)$，每次询问给定 $l,r$，求区间 $[l,r]$ 中的点构成的上凸壳包含的边数。

### 解题思路

考虑如何维护凸包，很朴素的想法是使用单调栈 $\mathcal O(N)$ 地维护，不过这道题有多组询问，显然不可行。

观察到数据范围很小，只有 $10^5$，可以允许一些根号的乱搞做法，由于连续加入点的总时间复杂度为 $\mathcal O(N)$，所以考虑使用只添加的回滚莫队。

从块的末尾到右端点的凸包已经维护好了，但是左端点到块末的点还没加入，如果此时继续用单调栈，最坏可能达到 $\mathcal O(QN)$，约等于暴力。但是由于每个询问只要插入块长个单点，可以直接在已经维护好的一半上二分，于是算法主体就做完了。

接下来平衡一下复杂度，设块长为 $B$，则块数为 $\frac{N}{B}$，使用单调栈向右拓展的复杂度为 $\mathcal O(\frac{N^2}{B})$，二分向左拓展的复杂度为 $\mathcal O(QB\log N)$。运用我们小学二年级就学过的基本不等式得到当块长取 $\frac{N}{\sqrt{Q\log N}}$ 时，复杂度取到最优。掏出计算器算一下大概是 $2\times 10^8$ 这么个数量级，不怎么跑得满。

还有就是包含于块内的询问直接暴力即可。

### 代码

```cpp
#include<bits/stdc++.h>
#define endl "\n"
using namespace std;
constexpr int N=100005,qN=2005;
struct Query{
	int l,r,i;
};
int n,q,l,r,L,S,top,ctop,stk[2*N],ans[N];
pair<int,int> cache[N];
vector<Query> p[qN];
long long h[N];
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>h[i];
	}
	cin>>q;
	if(n>1) L=ceil(n/sqrt(q*log2(n*1.)));
	else L=1;
	S=ceil(n*1./L);
	for(int i=1;i<=q;i++){
		cin>>l>>r;
		int id=ceil(l*1./L);
		if(r<min(id*L,n)){
			top=0;
			for(int j=l;j<=r;j++){
				while(top>1){
					int tp1=stk[top],tp2=stk[top-1];
					if((h[j]-h[tp1])*(tp1-tp2)>=(h[tp1]-h[tp2])*(j-tp1)){
						--top;
					}else break;
				}
				stk[++top]=j;
			}
			ans[i]=top;
			continue;
		}
		p[id].push_back({l,r,i});
	}
	for(int i=1;i<=S;i++){
		sort(p[i].begin(),p[i].end(),[](const Query &x,const Query &y){
			return x.r<y.r;
		});
		int R=min(i*L,n);
		top=N;
		for(auto P:p[i]){
			while(R<=P.r){
				while(top>N+1){
					int tp1=stk[top],tp2=stk[top-1];
					if((h[R]-h[tp1])*(tp1-tp2)>=(h[tp1]-h[tp2])*(R-tp1)){
						--top;
					}else break;
				}
				stk[++top]=R++;
			}
			int tail=N+1;
			for(int j=min(i*L,n)-1;j>=P.l;j--){
				if(tail<top){
					int lp=tail,rp=top;
					while(lp<rp){
						int mid=(lp+rp+1)/2;
						if((h[stk[mid]]-h[j])*(stk[mid]-stk[mid-1])>(h[stk[mid]]-h[stk[mid-1]])*(stk[mid]-j)){
							rp=mid-1;
						}else lp=mid;
					}
					tail=rp;
				}
				cache[++ctop]={--tail,j};
				swap(cache[ctop].second,stk[tail]);
			}
			ans[P.i]=top-tail+1;
			while(ctop){
				swap(cache[ctop].second,stk[cache[ctop].first]);
				--ctop;
			}
		}
	}
	for(int i=1;i<=q;i++){
		cout<<ans[i]-1<<endl;
	}
}
```
