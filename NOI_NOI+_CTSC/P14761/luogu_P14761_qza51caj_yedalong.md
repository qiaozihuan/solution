[![](https://img.shields.io/badge/Luogu-P14761-blue?style=for-the-badge&logo=luogu)](https://www.luogu.com.cn/problem/P14761)
[![](https://img.shields.io/badge/Luogu-Solution-blue?style=for-the-badge&logo=luogu)](https://www.luogu.com.cn/article/qza51caj)

本篇题解的做法不需要使用平衡树 ~~（其实是因为作者不会）~~。

## Solution

最烦的就是插入操作。

两种解决方法。第一种是直接使用平衡树进行维护。另一种是用权值树状数组或者权值线段树进行维护。

我这里用的是方法二。由于后面插入的会影响前面的，因此考虑倒过来维护。每一次往第 $x$ 个位置插入，就相当于找第 $x$ 个空位，这一步使用权值树状数组很容易维护。

接下来就是计算答案了。发现对于询问 $l$ 和 $r$，只有跨过 $l$ 和 $r$ 其中一个的括号对会被挤掉。因此现在考虑如何维护这个。能够发现满足条件的括号一定有左括号或右括号留在 $[l,r]$ 中。我们现在只考虑残留在 $(l,r)$ 中的右括号。按照一个很经典的技巧，将左括号赋值为 $-1$，右括号赋值为 $1$，然后对其作前缀。在 $[l,r]$ 中出现的最大值再减去 $l-1$ 这个位置上的前缀，就是中间区域多出来的右括号个数，大家可以停下来思考一下为什么。

左括号的个数同样可以维护，最后两种括号的个数相加乘二就是最终的答案了。

使用权值树状数组维护最终的位置需要的时间复杂度为 $O(n\log^2 n)$，可以通过此题。

:::success[代码]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#define mid (l+r>>1)
const int N=2e5+5;
int n,ll[N],rr[N],tree[2*N],maxn1[8*N],tag1[8*N],maxn2[8*N],tag2[8*N];
int lowbit(int x){return x&-x;}
void update(int x,int y){
	while(x<=2*n){
		tree[x]+=y;
		x+=lowbit(x);
	}
} 
int get_sum(int x){
	int res=0;
	while(x){
		res+=tree[x];
		x-=lowbit(x);
	}
	return res;
}
inline int lc(int x){return x<<1;}
inline int rc(int x){return x<<1|1;}
inline void push_up(int now){
	maxn1[now]=max(maxn1[lc(now)],maxn1[rc(now)]);
	maxn2[now]=max(maxn2[lc(now)],maxn2[rc(now)]);
}
inline void f1(int now,int k){maxn1[now]+=k,tag1[now]+=k;}
inline void f2(int now,int k){maxn2[now]+=k,tag2[now]+=k;}
inline void push_down(int now){
	f1(lc(now),tag1[now]);
	f1(rc(now),tag1[now]);
	tag1[now]=0;
	f2(lc(now),tag2[now]);
	f2(rc(now),tag2[now]);
	tag2[now]=0;
}
inline void update1(int now,int l,int r,int nl,int nr,int k){
	if(l>nr||r<nl) return;
	if(l>=nl&&r<=nr){
		f1(now,k);
		return;
	}
	push_down(now);
	update1(lc(now),l,mid,nl,nr,k);
	update1(rc(now),mid+1,r,nl,nr,k);
	push_up(now);
}
inline void update2(int now,int l,int r,int nl,int nr,int k){
	if(l>nr||r<nl) return;
	if(l>=nl&&r<=nr){
		f2(now,k);
		return;
	}
	push_down(now);
	update2(lc(now),l,mid,nl,nr,k);
	update2(rc(now),mid+1,r,nl,nr,k);
	push_up(now);
}
inline int query1(int now,int l,int r,int ql,int qr){
	if(l>qr||r<ql) return -1e9;
	if(l>=ql&&r<=qr) return maxn1[now];
	push_down(now);
	return max(query1(lc(now),l,mid,ql,qr),query1(rc(now),mid+1,r,ql,qr));
}
inline int query2(int now,int l,int r,int ql,int qr){
	if(l>qr||r<ql) return -1e9;
	if(l>=ql&&r<=qr) return maxn2[now];
	push_down(now);
	return max(query2(lc(now),l,mid,ql,qr),query2(rc(now),mid+1,r,ql,qr));
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i = 1;i<=n;i++) cin>>ll[i]>>rr[i],ll[i]++,rr[i]++;
	for(int i = 1;i<=2*n;i++) update(i,1);
	for(int i = n;i>=1;i--){
		int l=1,r=2*n,res;
		while(l<=r){
			if(get_sum(mid)<ll[i]) l=mid+1;
			else res=mid,r=mid-1;
		}
		ll[i]=res;
		update(res,-1);
		l=1,r=2*n;
		while(l<=r){
			if(get_sum(mid)<rr[i]) l=mid+1;
			else res=mid,r=mid-1;
		}
		rr[i]=res;
		update(res,-1);
	}
	for(int i = 1;i<=n;i++){
		int t1=query1(1,0,2*n,ll[i]-1,ll[i]-1);
		int t2=query1(1,0,2*n,ll[i],rr[i]);
		int t3=query2(1,1,2*n+1,rr[i]+1,rr[i]+1);
		int t4=query2(1,1,2*n+1,ll[i],rr[i]); 
		cout<<(t2-t1+t4-t3)*2<<'\n';
		update1(1,0,2*n,ll[i],2*n,-1);
		update1(1,0,2*n,rr[i],2*n,1);
		update2(1,1,2*n+1,1,ll[i],1);
		update2(1,1,2*n+1,1,rr[i],-1);
	}
	return 0;
}
