十分神奇的做法。

首先你可以发现一个点 $ i $ 与能到达的点 $ j $ 要满足的条件是若 $ p_i \le p_j $ 则需要满足 $ i-p_i \le j \le i+p_i $ 如果是 $ p_j \le p_i $ 则需要满足 $ i-p_i\le j \le i+p_i $ 前者是一个二维关系，后者是一个三维关系，但合并起来就成为一个四维关系，这时候如果你用处理多维的数据结构处理时间是一定会爆炸的。这时候笔者就写了个 K-D Tree，时间复杂度高达 $ O(n^{\frac{7}{4}}) $，这时候你可以注意到一个关键的信息，如果按照正常的最短路算法，所有的点的答案一定是它被第一次更新时的值，于是你就可以给你的 K-D Tree 加上一个如果该范围内的点全部更新过就退出的剪枝优化，那么这样一个区间修改会被进行，当且仅当该范围内的点没有被修改过，而点只有 $ n $ 个，K-D Tree 的树高是严格 $ \log n $ 的于是时间复杂度就降为了 $ O(n\log n) $ 了。

### code
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5;
int t,n,o,l,r,a[N],po[4],po1[4],z[N],root,bj[N],pp;
struct node{
	int x[4],mn[4],mx[4],mn1,z,l,r,id,add,fa,id1,po1,mx1;
}kd[N];
bool cmp(int i,int j)
{
	return kd[i].x[o]<kd[j].x[o];
}
void gx(int i)
{
	kd[i].add=0;
	kd[kd[i].l].fa=kd[kd[i].r].fa=i;
	if(!kd[i].z) kd[i].z=1e9;
	kd[i].mx1=kd[i].mn1=kd[i].z;
	kd[i].id1=kd[i].id;
	if(kd[i].l) 
	{
		kd[i].mx1=max(kd[i].mx1,kd[kd[i].l].mx1);
		if(kd[kd[i].l].mn1<kd[i].mn1)kd[i].mn1=kd[kd[i].l].mn1,kd[i].id1=kd[kd[i].l].id1;
	}
	if(kd[i].r)
	{
		kd[i].mx1=max(kd[i].mx1,kd[kd[i].r].mx1);
		if(kd[kd[i].r].mn1<kd[i].mn1)kd[i].mn1=kd[kd[i].r].mn1,kd[i].id1=kd[kd[i].r].id1;
	 } 
	for(int j=0;j<4;++j)
	{
		kd[i].mn[j]=kd[i].mx[j]=kd[i].x[j];
		if(kd[i].l) kd[i].mn[j]=min(kd[i].mn[j],kd[kd[i].l].mn[j]),kd[i].mx[j]=max(kd[i].mx[j],kd[kd[i].l].mx[j]);
		if(kd[i].r) kd[i].mn[j]=min(kd[i].mn[j],kd[kd[i].r].mn[j]),kd[i].mx[j]=max(kd[i].mx[j],kd[kd[i].r].mx[j]);
	}
}
int build(int l,int r,int id)
{
	if(l>r) return 0;
	int mid=(l+r)/2;
	o=id;
	nth_element(z+l,z+mid+1,z+r+1,cmp);
	int k=z[mid];
	kd[k].fa=0;
	kd[k].l=build(l,mid-1,id^1),kd[k].r=build(mid+1,r,id^1);
	gx(k);
	return k;
}
inline void pushdown(int i)
{
	if(kd[i].add)
	{
		if(kd[i].l)
		{
			if(!kd[kd[i].l].add) kd[kd[i].l].add=kd[i].add;
			else kd[kd[i].l].add=min(kd[kd[i].l].add,kd[i].add);
			if(kd[kd[i].l].id1!=-1)kd[kd[i].l].mn1=min(kd[kd[i].l].mn1,kd[i].add),kd[kd[i].l].z=min(kd[kd[i].l].z,kd[i].add);
		 } 
		if(kd[i].r)
		{
			if(!kd[kd[i].r].add) kd[kd[i].r].add=kd[i].add;
			else kd[kd[i].r].add=min(kd[kd[i].r].add,kd[i].add);
			if(kd[kd[i].r].id1!=-1)kd[kd[i].r].mn1=min(kd[kd[i].r].mn1,kd[i].add),kd[kd[i].r].z=min(kd[kd[i].r].z,kd[i].add);
		 } 
		kd[i].add=0;
	}
} 
inline void gx1(int i)
{
	if(kd[i].po1)
	{
		kd[i].mx1=0;
		kd[i].mn1=2e9;
		kd[i].id1=-1;
	}
	else 
	{
		kd[i].mx1=kd[i].mn1=kd[i].z;
		kd[i].id1=kd[i].id;
	}
	if(kd[i].l) 
	{
		kd[i].mx1=max(kd[i].mx1,kd[kd[i].l].mx1);
		if(kd[kd[i].l].mn1<kd[i].mn1)kd[i].mn1=kd[kd[i].l].mn1,kd[i].id1=kd[kd[i].l].id1;
	}
	if(kd[i].r)
	{
		kd[i].mx1=max(kd[i].mx1,kd[kd[i].r].mx1);
		if(kd[kd[i].r].mn1<kd[i].mn1)kd[i].mn1=kd[kd[i].r].mn1,kd[i].id1=kd[kd[i].r].id1;
	 } 
//	cout<<i<<" "<<kd[i].mn1<<" "<<kd[i].z<<" "<<kd[i].po1<<" "<<kd[i].id1<<" "<<kd[kd[i].l].mn1<<" "<<kd[i].r<<'\n';
}
void xg1(int i,int z)
{
	if(!i||kd[i].mx1<=z) return;
	int k=0;
	k|=(!(po[0]<=kd[i].mn[0]));
	k|=(!(po[3]<=kd[i].mn[3]&&kd[i].mx[3]<=po1[3]));
	if(!k)
	{
		if(!kd[i].add)kd[i].add=z;
		else kd[i].add=min(kd[i].add,z);
		if(kd[i].id1!=-1)kd[i].mn1=min(kd[i].mn1,z);
		if(!kd[i].po1)kd[i].z=min(kd[i].z,z);
		kd[i].mx1=min(kd[i].mx1,z);
		return;
	}
	if(po[0]>kd[i].mx[0]) return;
	if(po[3]>kd[i].mx[3]||po1[3]<kd[i].mn[3]) return;
	k=0;
	k|=(!(po[0]<=kd[i].x[0]));
	k|=(!(po[3]<=kd[i].x[3]&&kd[i].x[3]<=po1[3]));
	pushdown(i);
	if(!k)
		if(!kd[i].po1) kd[i].z=min(kd[i].z,z);
	xg1(kd[i].l,z),xg1(kd[i].r,z);
	gx1(i);
}
void xg2(int i,int z)
{
	if(!i||kd[i].mx1<=z) return;
	int k=0;
	k|=(!(kd[i].mx[0]<=po1[0]));
	k|=(!(kd[i].mx[1]<=po1[1]));
	k|=(!(po[2]<=kd[i].mn[2]));
	if(!k)
	{
		if(!kd[i].add)kd[i].add=z;
		else kd[i].add=min(kd[i].add,z);
		if(kd[i].id1!=-1)kd[i].mn1=min(kd[i].mn1,z);
		if(!kd[i].po1)kd[i].z=min(kd[i].z,z);
		kd[i].mx1=min(kd[i].mx1,z);
		return;
	}
	if(po1[0]<kd[i].mn[0]) return;
	if(po1[1]<kd[i].mn[1]) return;
	if(po[2]>kd[i].mx[2]) return;
	k=0;
	k|=(!(kd[i].x[0]<=po1[0]));
	k|=(!(kd[i].x[1]<=po1[1]));
	k|=(!(po[2]<=kd[i].x[2]));
	pushdown(i);
	if(!k)
		if(!kd[i].po1) kd[i].z=min(kd[i].z,z);
	xg2(kd[i].l,z),xg2(kd[i].r,z);
	gx1(i);
}
void xg1(int i)
{
	if(!i) return;
	gx1(i);
	xg1(kd[i].fa);
}
void xg2(int i)
{
	if(!i) return;
	xg2(kd[i].fa);
	pushdown(i);
}
int main()
{
//	freopen("P15180_9.in","r",stdin);
//	freopen("1.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>t;
	while(t--)
	{
		cin>>n>>l>>r;
		for(int i=1;i<=n;++i)
			cin>>a[i],kd[i].x[0]=a[i],kd[i].x[1]=i-a[i],kd[i].x[2]=i+a[i],kd[i].x[3]=i,kd[i].id=i,z[i]=i;
		kd[l].z=1;
		root=build(1,n,0);
		while(kd[root].id1!=r)
		{
			// a[i]>=a[j]
			int now=kd[root].id1,now1=kd[root].mn1;
			po[0]=a[now],po1[0]=1e9;
			// i>=l[j] i<=r[j]
			po[1]=-1e9,po1[1]=1e9;
			po[2]=-1e9,po1[2]=1e9;
			po[3]=now-a[now],po1[3]=now+a[now];
			xg1(root,now1+1);
			// a[i]<=a[j]
			po[0]=-1e9,po1[0]=a[now];
			// l[i]<=j r[i]>=j
			po[1]=-1e9,po1[1]=now;
			po[2]=now,po1[2]=1e9;
			po[3]=-1e9,po1[3]=1e9;
			xg2(root,now1+1);
			kd[now].po1=1;
			xg2(now);
			xg1(now);
		}
		cout<<kd[root].mn1-1<<'\n';
		for(int i=1;i<=n;++i)
			kd[i].z=0,kd[i].po1=0;
	}
	return 0;
 }
```
