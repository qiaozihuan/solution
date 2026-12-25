# 思路
除二分哈希外不需要任何高级的字符串算法。甚至没卡自然溢出。

首先第一段和第三段是好做的，直接在桶里找哈希值，`bool` 数组存是否合法。然后中间段由于不能枚举具体是哪个串，所以无法得到具体的哈希值，不能像一三段那样处理。换个思路，由于中间段要么是前缀要么是后缀，所以答案为中间段是前缀加上中间段是后缀减去中间段既是前缀也是后缀。先考虑中间段是前缀，后缀就直接反过来做一遍。这东西是可二分的，我们对每个位置 $i$ 求出 $r_i$ 表示最远的满足 $[i,r]$ 是某个前缀的 $r$ 的位置。数的时候就枚举第一段的结束位置 $i$，则第二段开始于 $i+1$，结束于 $[i+1,r_{i+1}]$ 的任意位置，于是可以直接前缀和算第三段的合法起始位置。  
现在考虑怎么数重复的。设 $l_i$ 表示最远的满足 $[l,i]$ 是后缀的位置 $l$（类似 $r_i$ 的定义），则问题变成对于每个 $i$ 求 $[i+1,r_{i+1}]$ 有多少 $j$ 满足 $[j+1,m]$ 是合法的且 $l_j\le i+1$。倒序枚举 $i$，于是当某个 $l_j>i+1$ 后就没法“复活”，所以直接丢进大根堆，每次扔掉一些堆顶。然后就只剩下单点修改区间查询了，树状数组就能做。
# 代码
仅供参考，写的很长而且很慢。
:::info[代码]
```cpp
#include<bits/stdc++.h>
#define lb(x) ((x)&-(x))
using namespace std;
int rd(){// {{{
	int r=0;bool w=0;char ch=getchar();
	while(ch<'0'||ch>'9')  w=ch=='-'?1:0,ch=getchar();
	while(ch>='0'&&ch<='9')  r=r*10+(ch^48),ch=getchar();
	return w?-r:r;
}// }}}
typedef unsigned long long ull;
const int N=5e5+5;
const ull BS=131;
int n,m,q,rig[N],lef[N],s1[N],s2[N],tr[N];
ull h[N],pw[N];
bool cx[N],xc[N];
char s[N],t[N];
unordered_set<ull> pre,suf;
inline ull get(int l,int r){return h[r]-h[l-1]*pw[r-l+1];}
inline void upd(int k,int x){for(;k<=m;k+=lb(k))  tr[k]+=x;}
inline int ask(int k){int ans=0;for(;k;k-=lb(k))  ans+=tr[k];return ans;}
signed main(){
	for(int i=pw[0]=1;i<N;i++)  pw[i]=pw[i-1]*BS;
	n=rd(),q=rd();
	for(int i=1;i<=n;i++){
		scanf("%s",s+1),m=strlen(s+1);
		for(int j=1;j<=m;j++)  h[j]=h[j-1]*BS+s[j];
		for(int j=1;j<=m;j++)  pre.insert(get(1,j)),suf.insert(get(j,m));
	}
while(q--){
	scanf("%s",t+1),m=strlen(t+1);
	h[0]=s1[0]=s2[m+1]=0;
	memset(tr+1,0,m+1<<2);
	for(int i=1;i<=m;i++)  h[i]=h[i-1]*BS+t[i];
	for(int i=1;i<=m;i++)
		cx[i]=(pre.find(get(1,i))!=pre.end())||(suf.find(get(1,i))!=suf.end()),
		xc[i]=(pre.find(get(i,m))!=pre.end())||(suf.find(get(i,m))!=suf.end());
	for(int i=1;i<=m;i++){
		s1[i]=s1[i-1];
		if(cx[i])  ++s1[i];
	}
	for(int i=m;i>=1;i--){
		s2[i]=s2[i+1];
		if(xc[i])  ++s2[i];
	}
	for(int i=1;i<=m;i++){
		if(pre.find(get(i,i))==pre.end()){rig[i]=0;continue;}
		int l=i,r=m;
		while(l<r){
			int mid=l+r+1>>1;
			if(pre.find(get(i,mid))==pre.end())  r=mid-1;
			else  l=mid;
		}
		rig[i]=l;
	}
	for(int i=m;i>=1;i--){
		if(suf.find(get(i,i))==suf.end()){lef[i]=0;continue;}
		int l=1,r=i;
		while(l<r){
			int mid=l+r>>1;
			if(suf.find(get(mid,i))==suf.end())  l=mid+1;
			else  r=mid;
		}
		lef[i]=l;
	}
	ull ans=0;
	for(int i=1;i<m-1;i++)if(cx[i]&&rig[i+1])
		ans+=s2[i+2]-s2[min(m+1,rig[i+1]+2)];
	for(int i=m;i>2;i--)if(xc[i]&&lef[i-1])
		ans+=s1[i-2]-s1[max(0,lef[i-1]-2)];
	priority_queue<pair<int,int> > pq;
	for(int i=m-2;i;i--){
		if(xc[i+2]&&lef[i+1])  pq.push({lef[i+1],i+1}),upd(i+1,1);
		while(!pq.empty()&&pq.top().first>i+1)  upd(pq.top().second,-1),pq.pop();
		if(cx[i])  ans-=ask(rig[i+1]);
	}
	printf("%lld\n",ans);
}
	return 0;
}
```
:::
