傻逼样例。

## 思路

考虑一棵子树对一个询问集合的贡献，有三种情况：子树完全在集合内，那么贡献是子树深度；子树完全在集合外，就没有贡献；深度区间相交但不包含，贡献为集合最大深度减子树根深度。

以上都可以直接树状树组维护。第三种限制转化为询问集合最大深度要在子树深度区间内。

## code

```cpp
#include<stdio.h>
#define N 1000009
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
inline void pr(long long x){if(x>9)pr(x/10);pc(x%10+'0');}
int n,m,h1[N],nxt1[N],d[N],h2[N],nxt2[N],dep[N],mxdp[N],cntsz[N];
long long ans[N],szsz[N],lxl[N];
template<typename t>
inline void upd(t*szsz,int i,int x)
	{if(i>0)for(;i<=n;szsz[i]+=x,i+=i&-i);}
template<typename t>
inline t qry(t*szsz,int i)
	{t ans=0;if(i>0)for(i>n&&(i=n);i;ans+=szsz[i],i&=i-1);return ans;}
inline void dfs(int i,int f)
{
	mxdp[i]=dep[i]=dep[f]+1;
	for(int j=h1[i];j;j=nxt1[j])
		if(dfs(j,i),mxdp[i]<mxdp[j])mxdp[i]=mxdp[j];
}
inline void dfs2(int i)
{
	for(int j=h2[i];j;j=nxt2[j])ans[j]-=qry(lxl,dep[i]+d[j])
		+qry(cntsz,n-dep[i]-d[j]-1)*(long long)(dep[i]+d[j]+1)
		-qry(szsz,n-dep[i]-d[j]-1);
	for(int j=h1[i];j;j=nxt1[j])dfs2(j);
	upd(lxl,mxdp[i],mxdp[i]-dep[i]+1);
	upd(szsz,n-mxdp[i],dep[i]);upd(cntsz,n-mxdp[i],1);
	upd(szsz,n-dep[i],-dep[i]);upd(cntsz,n-dep[i],-1);
	for(int j=h2[i];j;j=nxt2[j])ans[j]+=qry(lxl,dep[i]+d[j])
		+qry(cntsz,n-dep[i]-d[j]-1)*(long long)(dep[i]+d[j]+1)
		-qry(szsz,n-dep[i]-d[j]-1);
}
main()
{
	read(n);read(m);
	for(int i=2,f;i<=n;++i)read(f),nxt1[i]=h1[f],h1[f]=i;
	for(int i=1,w;i<=m;++i)read(w),read(d[i]),nxt2[i]=h2[w],h2[w]=i;
	dfs(1,1);dfs2(1);
	for(int i=1;i<=m;pr(ans[i++]),pc('\n'));pc(0);
}
```
