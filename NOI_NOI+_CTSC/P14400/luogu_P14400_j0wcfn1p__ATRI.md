神秘黑色分块题。  
这肯定没有黑，最多下位紫。   

---

### 思路

首先看数据。数据很小的同时还给了我们 9s 时限？支持我们多带一个 $\log$，那很好了。  

这个环一点用都没有，我们对于 $l > r$ 的情况，可以把它拆成两端，这样就是一个序列上的操作了。  

先考虑整块的操作。我们发现传送带上的寿司经过一整块后，如果块内有比它还大的寿司，传送带上的寿司一定会成为块内寿司的最大值。  
我们对于每一块使用一个大根堆来维护最大值，在每一次询问整块时对比大根堆堆顶和传送带上寿司的大小。如果传送带上寿司比堆顶寿司要小，那么让堆顶寿司成为传送带上的寿司，并且把原本传送带上的寿司扔进大根堆。  

再看散块如何处理。我们可以再弄一个小根堆，每一次整块操作时如果有修改，顺便将传送带上的寿司放进小根堆，即小根堆是所有整块操作时放进过这一块的寿司。  
有了这个小根堆，我们重构就很好做。很显然，小根堆里小的寿司肯定是前面的人先拿到。那么我们只需要从左往右遍历一遍这一块。如果出现小根堆堆顶比当前扫到的这个人手中的寿司还小，那么就用小根堆堆顶代替这个人的寿司，并且把这个人原本的寿司扔到小根堆中往后传。  
接下来直接暴力模拟。结束后不要忘记清空大小根堆并把重构后的数组放入大根堆！

复杂度为 $O(q \sqrt{n} \log n)$。

---

::::success[代码十分简单]

```cpp
/*
——我们的时间，就这样开始了。
海风吹拂着面颊……纯白色的羽毛从天空中降下。

我们手牵着手仰望着天空，立下要去恋爱的誓言————
*/
#include<bits/stdc++.h>
//#pragma GCC optimize(1,2,3,"Ofast","inline")
#define min(a,b) (a<b?a:b)
#define max(a,b) (a>b?a:b)
#define int long long
using namespace std;
inline int read(){
	int x=0,f=1;char ch=getchar();
	for(;ch>'9'||ch<'0';ch=getchar())if(ch=='-')f=-1;
	for(;ch>='0'&&ch<='9';){
		x=(x<<1)+(x<<3)+(ch^48);
		ch=getchar();
	}
	return x*f;
}
int n,q,h,t;
int a[400010],belong[400010];
int L[1000],R[1000];
priority_queue<int> qbig[1000];
priority_queue<int,vector<int>,greater<int> > qsml[1000];

inline int query(int l,int r,int x){
	int LL=belong[l],RR=belong[r];
	if(LL==RR){
		if(!qsml[LL].empty()){
			for(int i=L[LL];i<=R[LL];i++){
				if(qsml[LL].top()<a[i]){
					qsml[LL].push(a[i]);
					a[i]=qsml[LL].top();
					qsml[LL].pop();
				}
			}
		}
		while(!qsml[LL].empty())qsml[LL].pop();
		while(!qbig[LL].empty())qbig[LL].pop();
		for(int i=l;i<=r;i++)if(a[i]>x)swap(a[i],x);
		for(int i=L[LL];i<=R[LL];i++)qbig[LL].push(a[i]);
	}
	else {
		if(!qsml[LL].empty()){
			for(int i=L[LL];i<=R[LL];i++){
				if(qsml[LL].top()<a[i]){
					qsml[LL].push(a[i]);
					a[i]=qsml[LL].top();
					qsml[LL].pop();
				}
			}
		}
		while(!qsml[LL].empty())qsml[LL].pop();
		while(!qbig[LL].empty())qbig[LL].pop();
		for(int i=l;i<=R[LL];i++)if(a[i]>x)swap(a[i],x);
		for(int i=L[LL];i<=R[LL];i++)qbig[LL].push(a[i]);
		for(int i=belong[l]+1;i<=belong[r]-1;i++){
			if(qbig[i].top()>x){
				qbig[i].push(x);
				qsml[i].push(x);
				x=qbig[i].top();
				qbig[i].pop();
			}
		}
		if(!qsml[RR].empty()){
			for(int i=L[RR];i<=R[RR];i++){
				if(qsml[RR].top()<a[i]){
					qsml[RR].push(a[i]);
					a[i]=qsml[RR].top();
					qsml[RR].pop();
				}
			}
		}
		while(!qsml[RR].empty())qsml[RR].pop();
		while(!qbig[RR].empty())qbig[RR].pop();
		for(int i=L[RR];i<=r;i++)if(a[i]>x)swap(a[i],x);
		for(int i=L[RR];i<=R[RR];i++)qbig[RR].push(a[i]);
	}
	return x;
}



signed main(){
	n=read(),q=read();
	h=sqrt(n),t=n/h;
	if(n%h)t++;
	
	for(int i=1;i<=n;i++)a[i]=read(),belong[i]=(i-1)/h+1,qbig[belong[i]].push(a[i]);
	for(int i=1;i<=t;i++)L[i]=(i-1)*h+1,R[i]=min(i*h,n);
	
	while(q--){
		int l=read(),r=read(),x=read();
		if(l>r){
			int ans=query(l,n,x);
			cout<<query(1,r,ans)<<'\n';
		}
		else {
			cout<<query(l,r,x)<<'\n';
		}
	}
	return 0;
}
```
