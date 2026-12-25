怎么这题还可以写题解呢？

K-D Tree 较为板子的题目吧。

符号约定：记二元组 $(a,b)\le(c,d)$，当且仅当 $a\le b$ 且 $c\le d$，可以递归定义（也就是说可以接受 $((a,b),(c,d))$ 这种形式）。

首先朴素 dp，设 $f_i$ 表示只有前 $i$ 个点的答案，则显然 $f_i=\max\limits_{((a_j,b_j),(c_j,d_j))\le((a_i,b_i),(c_i,d_i))}f_j+1$。

然后很容易发现可以随便选个东西比如 $a$ 排序，剩下三维假装是三个坐标依次扔 KDT 里，维护一下三维区间点数就可。

时间复杂度 $O(n^{\frac{5}{3}})$。

Code：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=50005,L=20;
struct dat
{
	int t,x,y,z;
}p[N];
struct node
{
	int x[3],w,mks,lc,rc,mn[3],mx[3];
	#define x(i,j) kdt[i].x[j]
	#define mn(i,j) kdt[i].mn[j]
	#define mx(i,j) kdt[i].mx[j]
	#define w(i) kdt[i].w
	#define mks(i) kdt[i].mks
	#define lc(i) kdt[i].lc
	#define rc(i) kdt[i].rc
}kdt[N];
int n,cnt,tot,rec[N],ans,rt[L],ql[3],qr[3];
void del(int &u)
{
	if(!u)return;
	rec[++cnt]=u;
	del(lc(u));
	del(rc(u));
	u=0;
}
void pushup(int u)
{
	mks(u)=max(max(mks(lc(u)),mks(rc(u))),w(u));
	for(int i:{0,1,2})
	{
		mn(u,i)=mx(u,i)=x(u,i);
		if(lc(u))
		{
			mn(u,i)=min(mn(u,i),mn(lc(u),i));
			mx(u,i)=max(mx(u,i),mx(lc(u),i));
		}
		if(rc(u))
		{
			mn(u,i)=min(mn(u,i),mn(rc(u),i));
			mx(u,i)=max(mx(u,i),mx(rc(u),i));
		}
	}
}
int build(int l,int r,int d)
{
	int mid=l+r>>1;
	nth_element(rec+l,rec+mid,rec+r+1,[d](int a,int b){return x(a,d)<x(b,d);});
	int rt=rec[mid];
	if(l<mid)lc(rt)=build(l,mid-1,(d+1)%3);
	if(r>mid)rc(rt)=build(mid+1,r,(d+1)%3);
	pushup(rt);
	return rt;
}
void update(int x[],int w)
{
	tot++;
	for(int i:{0,1,2})x(tot,i)=x[i];
	w(tot)=w;
	rec[cnt=1]=tot;
	for(int i=0;;i++)
	{
		if(rt[i])del(rt[i]);
		else
		{
			rt[i]=build(1,cnt,0);
			break;
		}
	}
}
int query(int u,int l[],int r[])
{
	if(!u)return 0;
	int f=1;
	for(int i:{0,1,2})f&=(l[i]<=mn(u,i)&&mx(u,i)<=r[i]);
	if(f)return mks(u);
	for(int i:{0,1,2})if(mx(u,i)<l[i]||mn(u,i)>r[i])return 0;
	f=1;
	for(int i:{0,1,2})f&=(l[i]<=x(u,i)&&x(u,i)<=r[i]);
	return max(max(query(lc(u),l,r),query(rc(u),l,r)),f*w(u));
}
int main()
{
	cin>>n;
	for(int i=1;i<=n;i++)cin>>p[i].t>>p[i].x>>p[i].y>>p[i].z;
	sort(p+1,p+n+1,[](dat a,dat b)->bool{if(a.t!=b.t)return a.t<b.t;if(a.x!=b.x)return a.x<b.x;if(a.y!=b.y)return a.y<b.y;if(a.z!=b.z)return a.z<b.z;return 0;});
	for(int i=1,la;i<=n;i++)
	{
		ql[0]=ql[1]=ql[2]=0xc0c0c0c0;
		qr[0]=p[i].x;qr[1]=p[i].y;qr[2]=p[i].z;
		la=0;
		for(int i=0;i<L;i++)la=max(la,query(rt[i],ql,qr)+1);
		update(qr,la);
		ans=max(ans,la);
	}
	cout<<ans;
}
```
