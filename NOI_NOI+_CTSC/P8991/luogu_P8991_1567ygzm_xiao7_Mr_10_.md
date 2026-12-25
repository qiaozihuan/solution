## 前言

update: 感谢 @Idtwtei 指出本篇题解的复杂度分析错误。

## Step 1 算法设计

首先，将序列做前缀和得到前缀和数组 $sum$。

注意到数据是随机的，也就是说所有数**等概率出现**。这是一个重要的性质，根据[随机游走](https://blog.csdn.net/qq_43186282/article/details/114585885)的结论可以知道 $sum$ 的单调栈期望大小是根号级别的。

但单调栈大小当然不是 $\log$ 级别的，因为 $sum$ 数组并不是均匀分布的！

所以显然对于一个固定的左右端点，只有相应所构造的单调栈上的节点才可能成为答案。

所以我们有一个初步的方法，暴力对于每个点构造单调栈，然后线段树维护。这就是某篇题解的 $O(n \sqrt n \log n)$ 算法。

## Step 2 算法优化

这个算法肯定是不行的，我们需要优化到 $O(n \sqrt n)$。

这个单调栈的性质对于左右端点均成立，所以对于一个确定的右端点来说，左端点**也应该在**单调栈上

为了得到这样的单调栈，我们可以考虑分治算法。

首先我们设 $Solve(l,r,S)$ 表示区间 $[l,r]$ 范围内待处理的询问集合为 $S$。

我们考虑区间中点 $mid$。我们对 $mid$ 建两个单调栈，一个以 $mid$ 为右端点维护后缀最小值，一个以 $mid$ 为左端点维护前缀最小值。

然后注意到实际上这两个单调栈的长度期望为 $\sqrt{r-l+1}$，也就是区间长度，暴力维护即可。

## Step 3 总结和实现

分析一下时间复杂度，分治每层显然我们需要维护 $n$ 长度的块，还需要枚举单调栈对某个端点的答案，然后一共有 $\log n$ 层，所以时间复杂度是 $O(n\sqrt n+n \log n)$ 的。

也就是 $T(n)=T(\frac{n}{2}) \times 2 \ + O(n\sqrt{n})$。

这题细节问题提一下。

1. 维护询问集合可用一个 vector 存储。

2. 注意不要关同步流，反正我因为这个怒调 3 小时。

以下是轻微压行的抽象代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=5e5+5,inf=1e18;
struct Point{
	int l,r,id;
};
vector <Point> wt;
int a[N],n,q,sum[N];
int gcd(int x,int y){
	if(!y)return x;
	return gcd(y,x%y);
}
struct TLH{
	int fz,fm;
	inline bool operator<(const TLH &x)const{return fz*x.fm<x.fz*fm;}
}ans1[N],ans2[N],st[3005][3005],ans[N];
TLH calc(int l,int r){if(l>r)swap(l,r);return (TLH){(sum[r]-sum[l])*(sum[r]-sum[l]),r-l};};
struct tlhl{
	int top,c[N];
	inline void init(){top=0;}
	inline void pop(int op,int x){
		if(op)while(top&&(sum[c[top]]<=x))top--;
		else while(top&&(sum[c[top]]>=x))top--;
	}
	inline void insert(int x){c[++top]=x;}
}f,g;
int len1,len2,pos1[N],pos2[N],col1[N],col2[N];
inline void work(int l,int r,vector<Point>tlh){
	if(l==r||tlh.empty())return;
	vector <Point> tlh1,tlh2;tlh1.clear();tlh2.clear();f.init();g.init();len1=len2=0;
	int mid=(l+r)>>1,maxn=-inf,minn=inf;
	ans1[mid+1]=ans2[mid]=(TLH){-1,0};
	for(int i = mid;i >= l;i--){
		ans1[i]=ans1[i+1],f.pop(1,sum[i]);g.pop(0,sum[i]);
		for(int j = 1;j <= f.top;j++)ans1[i]=max(ans1[i],calc(i,f.c[j]));
		for(int j = 1;j <= g.top;j++)ans1[i]=max(ans1[i],calc(i,g.c[j]));
		f.c[++f.top]=g.c[++g.top]=i;
	}
	f.init();g.init();
	for(int i = mid+1;i <= r;i++){
		ans2[i]=ans2[i-1],f.pop(1,sum[i]),g.pop(0,sum[i]);
		for(int j = 1;j <= f.top;j++)ans2[i]=max(ans2[i],calc(i,f.c[j]));
		for(int j = 1;j <= g.top;j++)ans2[i]=max(ans2[i],calc(i,g.c[j]));
		f.c[++f.top]=g.c[++g.top]=i;
	}
	for(int i = mid;i >= l;i--){
		if(maxn<sum[i])maxn=sum[i],col1[++len1]=i;
		if(minn>sum[i])minn=sum[i],col1[++len1]=i;
		pos1[i]=len1;
	}maxn=-inf,minn=inf;
	for(int i = mid+1;i <= r;i++){
		if(maxn<sum[i])maxn=sum[i],col2[++len2]=i;
		if(minn>sum[i])minn=sum[i],col2[++len2]=i;
		pos2[i]=len2;
	}
	for(int i = 1;i <= len1;i++){
		for(int j = 1;j <= len2;j++){
			st[i][j]=calc(col1[i],col2[j]);
			if(i>1)st[i][j]=max(st[i][j],st[i-1][j]);
			if(j>1)st[i][j]=max(st[i][j],st[i][j-1]);
		}
	}
	int cd=tlh.size();
	for(int i = 0;i < cd;i++){
		if(tlh[i].r<=mid)tlh1.push_back(tlh[i]);
		else if(tlh[i].l>mid)tlh2.push_back(tlh[i]);
		else ans[tlh[i].id]=max(max(ans1[tlh[i].l],ans2[tlh[i].r]),st[pos1[tlh[i].l]][pos2[tlh[i].r]]);
	}work(l,mid,tlh1);work(mid+1,r,tlh2);
}int l ,r;
signed main(){
	cin >> n;
	for(int i = 1;i <= n;i++)cin >> a[i],sum[i]=sum[i-1]+a[i];
	cin >> q;
	for(int i = 1;i <= q;i++)cin >> l >> r,wt.push_back((Point){l-1,r,i});
	work(0,n,wt);
	for(int i = 1;i <= q;i++)cout << ans[i].fz/gcd(ans[i].fz,ans[i].fm) << " " << ans[i].fm/gcd(ans[i].fz,ans[i].fm) << "\n";
	return 0;
}
```
