## 思路

考虑如何避开一个数字。子区间应当放在某个数字的相邻两次出现之间，或者第一次出现与左端点之间，或者最后一次出现与右端点之间。

根据套路，转化成维护 $(i,last_i)$ 状物。$last_i$ 为 $a_i$ 上一次出现的下标，$next_i$ 为下一次出现的下标。

直接扫描线。

第一种情况直接搞最大的距离。

第二种情况找满足 $i<l\leq next_i\leq r$ 的最大的 $next_i$，对着 $i$ 扫即可。

第三种情况与第二种相似。

都可以树状数组解决。

## code

```cpp
#include<stdio.h>
#include<string.h>
#define N 2000009
inline char nc()
{
	static char buf[99999],*l,*r;
	return l==r&&(r=(l=buf)+fread(buf,1,99999,stdin),l==r)?EOF:*l++;
}
inline void read(int&x)
{
	char c=nc();for(;c<'0'||'9'<c;c=nc());
	for(x=0;'0'<=c&&c<='9';x=(x<<3)+(x<<1)+(c^48),c=nc());
}
inline void pc(char x)
{
	static char buf[99999],*r=buf;
	(!x||(*r++=x,r==buf+99999))&&(fwrite(buf,1,r-buf,stdout),r=buf);
}
inline void pr(int x){if(x>9)pr(x/10);pc(x%10+'0');}
int n,m,a[N],b[N],lst[N],l[N],r[N],h[N],nxt[N],ans[N],szsz[N];
inline void max(int&x,int y){if(x<y)x=y;}
inline void upd(int i,int x){for(++i;i<=n+2;max(szsz[i],x),i+=i&-i);}
inline int qry(int i)
	{int ans=0;for(++i;i;max(ans,szsz[i]),i&=i-1);return ans;}
main()
{
	read(n);read(m);
	for(int i=1;i<=n;++i)read(a[i]),lst[i]=b[a[i]],b[a[i]]=i;
	for(int i=1;i<=m;++i)read(l[i]),read(r[i]),nxt[i]=h[r[i]],h[r[i]]=i;
	for(int i=1;i<=n;++i)
	{
		upd(n-lst[i],i-lst[i]-1);
		for(int j=h[i];j;j=nxt[j])max(ans[j],qry(n-l[j]));
	}
	memset(szsz,0,sizeof(szsz));
	for(int i=1;i<N;++i)if(b[i])upd(n-b[i],n-b[i]);
	for(int i=n;i;--i)
	{
		for(int j=h[i];j;j=nxt[j])max(ans[j],qry(n-l[j])-(n-i));
		upd(n-lst[i],n-lst[i]);
	}
	memset(szsz,0,sizeof(szsz));memset(h,0,sizeof(h));
	for(int i=1;i<N;b[i++]=n+1);
	for(int i=n;i;--i)lst[i]=b[a[i]],b[a[i]]=i;
	for(int i=1;i<=m;++i)nxt[i]=h[l[i]],h[l[i]]=i;
	for(int i=1;i<N;++i)if(b[i]<=n)upd(b[i],b[i]);
	for(int i=1;i<=n;++i)
	{
		for(int j=h[i];j;j=nxt[j])max(ans[j],qry(r[j])-i);
		upd(lst[i],lst[i]);
	}
	for(int i=1;i<=m;pr(ans[i++]),pc('\n'));pc(0);
}
```
