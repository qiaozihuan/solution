这个题解不写白不写。

看到这个形式就感觉很主席树，然后考虑怎么排序。

字典序的排序即找到第一个不一样的然后看谁大。

这个东西显然可以区间维护哈希然后线段树二分，把这个当成 cmp 之后 sort 一下即可。

复杂度 $O(n\log^2n)$。

```cpp
#include<bits/stdc++.h>
#define sd std::
#define int long long
#define F(i,a,b) for(int i=(a);i<=(b);i++)
#define ff(i,a,b) for(int i=(a);i>=(b);i--)
#define me(x,y) memset(x,y,sizeof x)
#define pii sd pair<int,int>
#define X first
#define Y second
#define dbg(x) sd cout<<#x<<":"<<x<<" "
#define dg(x) sd cout<<#x<<":"<<x<<"\n"
#define inf 1e10
int read(){int w=1,c=0;char ch=getchar();for(;ch>'9'||ch<'0';ch=getchar()) if(ch=='-') w=-1;for(;ch>='0'&&ch<='9';ch=getchar()) c=(c<<3)+(c<<1)+ch-48;return w*c;}
void printt(int x){if(x>9) printt(x/10);putchar(x%10+48);}
void print(int x){if(x<0) putchar('-'),printt(-x);else printt(x);}
void put(int x){print(x);putchar('\n');}
void printk(int x){print(x);putchar(' ');}
const int N=5e5+10,P=1e9+9,base=131;
int n,m,po[N],rt[N],p[N],a[N];
struct node
{
	int l,r,val;//区间维护hash值
}s[N*40];
#define ls(k) s[k].l
#define rs(k) s[k].r
int num;
void built(int &k,int l,int r)
{
	k=++num;
	if(l==r)
	{
		s[k].val=a[l];
		return;
	}
	int mid=l+r>>1;
	built(ls(k),l,mid);
	built(rs(k),mid+1,r);
	s[k].val=(s[ls(k)].val*po[r-mid]%P+s[rs(k)].val)%P;
}
void update(int &k,int las,int l,int r,int x,int v)//主席树维护修改
{
	k=++num;
	s[k]=s[las];
	if(l==r)
	{
		s[k].val=v;
		return;
	}
	int mid=l+r>>1;
	if(x<=mid) update(ls(k),ls(las),l,mid,x,v);
	else update(rs(k),rs(las),mid+1,r,x,v);
	s[k].val=(s[ls(k)].val*po[r-mid]%P+s[rs(k)].val)%P;
}
int find(int x,int y,int l,int r)//从l~r中找第一个不一样的
{
	if(l==r) return s[x].val<s[y].val;
	if(s[x].val==s[y].val) return -1;//没有
	int mid=l+r>>1;
	if(s[ls(x)].val==s[ls(y)].val) return find(rs(x),rs(y),mid+1,r);
	return find(ls(x),ls(y),l,mid);
}
int cmp(int x,int y)
{
	int val=find(rt[x],rt[y],1,n);
	if(~val) return val;
	return x<y;
}
void solve()
{
	n=read();m=read();
	po[0]=1;
	F(i,1,n) po[i]=po[i-1]*base%P;
	F(i,1,n) a[i]=read();
	built(rt[1],1,n);
	F(i,2,m)
	{
		int x=read(),v=read();
		update(rt[i],rt[i-1],1,n,x,v);
	}
	F(i,1,m) p[i]=i;
	sd sort(p+1,p+1+m,cmp);
	F(i,1,m) printk(p[i]);
}
signed main()
{
// 	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	int T=1;
	// T=read();
	while(T--) solve();
    return 0;
}
```
