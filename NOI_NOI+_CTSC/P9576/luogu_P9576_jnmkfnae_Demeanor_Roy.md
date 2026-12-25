- [原题链接](https://www.luogu.com.cn/problem/P9576)

------------

不妨分两部分计算答案：$t$ 为 $s$ 某个子串，$t$ 为 $s$ 两个子串的拼接。

前者跑一遍 kmp，每次匹配成功时 $l',r'$ 确定，加上 $l,r$ 位置的方案数即可。

重点来看后者。求出 $f_i,g_i$ 分别表示以 $s_i$ 开始能与 $t$ 匹配的最长前缀，以 $s_i$ 结束能与 $t$ 匹配的最长后缀。这个可以用 exkmp 在 $O(n)$ 内求出。

考虑对于某对 $l,r$，若满足 $r-l+1 > m$，则可以产生 $\min(f_l,g_r,f_l+g_r+1-\vert t \vert,\vert t \vert -1)$ 的贡献。这一点手玩一下不难察觉。

双指针维护 $l$ 以及对其合法的 $r$，贡献可以拆成 $g$ 的区间加和 $f$ 区间查，树状数组维护即可。时间复杂度 $O(n \log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define LL long long
const int N=4e5+10;
int n,m,f[N],g[N],z[N],nx[N];
char s[N],t[N];
LL ans;
struct BIT
{
	LL C1[N],C2[N];
	inline void add(int x,int y,LL C[]){for(;x<=min(n,m);x+=x&-x) C[x]+=y;}
	inline LL query(int x,LL C[]){LL res=0;for(;x;x-=x&-x) res+=C[x];return res;}
	inline void add(int l,int r)
	{
		if(l>r) return;
		add(l,1,C1);add(l,l,C2);
		add(r+1,-1,C1);add(r+1,-(r+1),C2);
	}
	inline LL query(int l,int r){return query(l-1,C1)*(r-l+1)+(query(r,C1)-query(l-1,C1))*(r+1)-query(r,C2)+query(l-1,C2);}
}C;
inline LL calc(int x){return 1ll*x*(x+1)/2;}
inline void kmp()
{
	for(int i=2,j=0;i<=m;i++)
	{
		while(j&&t[i]!=t[j+1]) j=nx[j];
		if(t[i]==t[j+1]) ++j;nx[i]=j;
	}
	for(int i=1,j=0;i<=n;i++)
	{
		while(j&&s[i]!=t[j+1]) j=nx[j];
		if(s[i]==t[j+1]) ++j;if(j==m) ans+=calc(i-m)+calc(n-i);
	}
}
inline void exkmp(int n,int m,char a[],char b[],int p[])
{
	z[1]=n;
	for(int i=2,r=0,c=0;i<=n;i++)
	{
		z[i]=(r>=i?min(r-i+1,z[i-c+1]):0);
		while(i+z[i]<=n&&a[z[i]+1]==a[i+z[i]]) ++z[i];
		if(i+z[i]-1>r) r=i+z[i]-1,c=i;
	}
	for(int i=1,r=0,c=0;i<=m;i++)
	{
		p[i]=(r>=i?min(r-i+1,z[i-c+1]):0);
		while(p[i]+1<=n&&i+p[i]<=m&&a[p[i]+1]==b[i+p[i]]) ++p[i];
		if(i+p[i]-1>r) r=i+p[i]-1,c=i;
	}
}
int main()
{
	scanf("%s%s",s+1,t+1);
	n=strlen(s+1);m=strlen(t+1);
	kmp();exkmp(m,n,t,s,f);reverse(t+1,t+m+1);reverse(s+1,s+n+1);exkmp(m,n,t,s,g);reverse(g+1,g+n+1);
	for(int i=n,j=n+1;i>=1;i--)
	{
		while(j-i>m) --j,C.add(1,g[j]);
		f[i]=min(f[i],m-1);ans+=C.query(m-f[i],m-1);
	}
	printf("%lld",ans);
	return 0;
}
```
