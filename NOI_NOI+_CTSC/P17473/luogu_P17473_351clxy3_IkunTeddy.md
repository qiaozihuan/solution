# 题目大意

给一个长为 $n$ 的序列 $a_1,a_2,\cdots,a_n$，求 $a$ 的所有本质不同的连续子序列的最大值之和。

# 题目分析

感觉跟求字符串的本质不同子串非常像，所以我们考虑建出 SA 并求出 height 数组，那么我们只需要减掉两个相邻后缀的所有公共前缀的贡献即可，相当于有若干个查询 $(l,r)$，要求出 $\sum\limits_{i=l}^{r} Q_{max}(l,i)$。

这个也是简单的，我们考虑倒着扫描线 $l$，并对每个 $i$ 维护出当前的 $Q_{max}(l,i)$，维护一个单调栈，从 $l+1\to l$ 时，弹出栈顶时，栈顶到次栈顶这段区间的值都会变成 $a_l$，改一下即可。就是一个区间加，区间查问题，简单维护即可。

时间复杂度 $O(n\log n)$。

# Code

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
//
const int maxn=2e5+10;
int T,n,N,Case;
ll ans;
int a[maxn],disc[maxn];
int stk[maxn],top;
int sa[maxn],rnk[maxn],height[maxn];
vector<int>vt[maxn];
inline void init_SA(){
	int m=N;
	static int t[maxn],dbf[maxn],x[maxn],y[maxn],last[maxn];
	for(int i=1;i<=m;i++)t[i]=0;
	for(int i=1;i<=n;i++)t[x[i]=a[i]]++;
	for(int i=1;i<=m;i++)t[i]+=t[i-1];
	for(int i=n;i>=1;i--)dbf[t[x[i]]--]=i;
	for(int k=1;k<=n;k<<=1){
		int tmp=0;
		for(int i=n-k+1;i<=n;i++)y[++tmp]=i;
		for(int i=1;i<=n;i++)if(dbf[i]>k)y[++tmp]=dbf[i]-k;
		for(int i=1;i<=m;i++)t[i]=0;
		for(int i=1;i<=n;i++)t[x[y[i]]]++;
		for(int i=1;i<=m;i++)t[i]+=t[i-1];
		for(int i=n;i>=1;i--)dbf[t[x[y[i]]]--]=y[i];
		for(int i=1;i<=n;i++)last[i]=x[i];
		m=0;
		x[dbf[1]]=++m;
		for(int i=2;i<=n;i++){
			if(dbf[i]<=n-k+1&&dbf[i-1]<=n-k+1&&last[dbf[i]]==last[dbf[i-1]]&&last[dbf[i]+k]==last[dbf[i-1]+k])x[dbf[i]]=m;
			else x[dbf[i]]=++m;
		}
	}
	for(int i=1;i<=n;i++)sa[i]=dbf[i],rnk[i]=x[i];

	int p=0;
	for(int i=1;i<=n;i++){
		if(p)p--;
		if(rnk[i]==1)continue ;
		while(i+p<=n&&sa[rnk[i]-1]+p<=n&&a[i+p]==a[sa[rnk[i]-1]+p])p++;
		height[rnk[i]]=p;
	}
	for(int i=2;i<=n;i++)vt[sa[i]].push_back(sa[i]+height[i]-1);
}
ll ft1[maxn],ft2[maxn];
inline int lowbit(const int &x){return -x&x;}
inline void update(int l,int r,int k){
	for(int i=l;i<=n;i+=lowbit(i))ft1[i]+=k,ft2[i]+=1ll*k*l;
	for(int i=r+1;i<=n;i+=lowbit(i))ft1[i]-=k,ft2[i]-=1ll*k*(r+1);
}
inline ll ask(int l,int r){
	ll ans=0;
	for(int i=r;i>=1;i-=lowbit(i))ans+=ft1[i]*(r+1)-ft2[i];
	for(int i=l-1;i>=1;i-=lowbit(i))ans-=ft1[i]*l-ft2[i];
	return ans;
}
int main(){
	cin>>T;
	while(T--){
		cin>>n;
		for(int i=1;i<=n;i++)cin>>a[i],disc[i]=a[i];
		sort(disc+1,disc+n+1);N=unique(disc+1,disc+n+1)-disc-1;
		for(int i=1;i<=n;i++)a[i]=lower_bound(disc+1,disc+N+1,a[i])-disc;
		for(int i=1;i<=n;i++)vt[i].clear();
		init_SA();
		for(int i=1;i<=n;i++)ft1[i]=ft2[i]=0;
		stk[top=0]=n+1;
		ans=0;
		for(int i=n;i>=1;i--){
			while(top&&a[i]>a[stk[top]])update(stk[top],stk[top-1]-1,-disc[a[stk[top]]]),top--;
			update(i,stk[top]-1,disc[a[i]]);
			stk[++top]=i;
			ans+=ask(i,n);
			for(int x:vt[i])ans-=ask(i,x);
		}
		cout<<ans<<'\n';
	}
	
	return 0;
}
```
