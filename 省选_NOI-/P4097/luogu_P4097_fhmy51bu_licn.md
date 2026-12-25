[题目链接](https://www.luogu.com.cn/problem/P4097)

本题是板题我们讲一下**李超线段树**。

李超线段树是通过斜率和某一点的位置关系，从而判断两条线的关系。主要是通过将其转化为平面直角坐标系上，维护区间中最高的点。

## **如何通过斜率和在某一点的位置关系？**

![](https://cdn.luogu.com.cn/upload/image_hosting/tah6ekbv.png)

我们发现两条线在横坐标为 $3$ 的点相交，在横坐标小于 $3$ 时，$CD$在 $AB$ 上面，而横坐标大 $3$ 时，$AB$在 $CD$ 上面。我们需要通过用 $mid$ 来判断关系。如上图，$mid=4$，我们发现 $AB$ 在 $CD$ 上且 $AB$ 的斜率大于 $CD$ 的斜率，那么 $mid$ 右边的 $AB$ 一定大于 $CD$，而 $mid$ 左边不确定就继续去判断，直到 $mid$ 等于交点时停止。

### **分类：**
两条线段分别为 $a$，$b$。（$slope$ 为斜率）

当 $slope(a)$ 大于 $slope(b)$ 且 $a$ 与 $mid$ 交点的纵坐标大于 $b$ 与 $mid$ 交点的纵坐标，则 $mid$ 右边 $a$ 上点的纵坐标都是大于 $b$ 上点的纵坐标，$mid$ 左边不确定。

当 $slope(a)$ 大于 $slope(b)$ 且 $a$ 与 $mid$ 交点的纵坐标小于 $b$ 与 $mid$ 交点的纵坐标，则 $mid$ 左边 $b$ 上点的纵坐标都是大于 $a$ 上点的纵坐标，$mid$ 右边不确定。

当 $slope(a)$ 小于 $slope(b)$ 且 $a$ 与 $mid$ 交点的纵坐标小于 $b$ 与 $mid$ 交点的纵坐标，则 $mid$ 右边 $b$ 上点的纵坐标都是大于 $a$ 上点的纵坐标，$mid$ 左边不确定。

当 $slope(a)$ 小于 $slope(b)$ 且 $a$ 与 $mid$ 交点的纵坐标大于 $b$ 与 $mid$ 交点的纵坐标，则 $mid$ 左边 $a$ 上点的纵坐标都是大于 $b$ 上点的纵坐标，$mid$ 右边不确定。

注意：本题是区间修改，单点查询。但是区间修改不需要下传懒惰标记，但是在查询时，我们取出它自己和它儿子中最大的。

## **code**

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e5+10,Mx=39989,My=1e9;
const double eps=1e-8;
int n,last,tot;
struct node
{
	double slope,z;
}a[N];
struct node2
{
	int l,r,num;
}t[N<<3];
double point(int x,int p)
{
	return (double)x*a[p].slope+a[p].z;
}
bool judge(int p,int q,int x)
{
	double f1=point(x,p),f2=point(x,q);
	return fabs(f1-f2)<=eps?p>q:f1<f2;
}
void build(int p,int l,int r)
{
	t[p].l=l,t[p].r=r;
	if(l==r)return;
	int mid=l+r>>1;
	build(p<<1,l,mid);
	build(p<<1|1,mid+1,r);
}
void modify(int p,int l,int r,int x)
{
	int mid=t[p].l+t[p].r>>1;
	if(l<=t[p].l&&t[p].r<=r)
	{
		if(judge(t[p].num,x,mid))swap(x,t[p].num);
		if(judge(x,t[p].num,t[p].l)&&judge(x,t[p].num,t[p].r))return;
		if(judge(t[p].num,x,t[p].l))modify(p<<1,l,r,x);
		if(judge(t[p].num,x,t[p].r))modify(p<<1|1,l,r,x);
		return;
	}
	if(l<=mid)modify(p<<1,l,r,x);
	if(r>mid)modify(p<<1|1,l,r,x);
}
int query(int p,int x)
{
	if(t[p].l==t[p].r)return t[p].num;
	int ret=0;
	int mid=t[p].l+t[p].r>>1;
	if(x<=mid)ret=query(p<<1,x);
	else ret=query(p<<1|1,x);
	if(judge(ret,t[p].num,x))ret=t[p].num;
	return ret;
}
signed main(){
	cin>>n;
	build(1,1,Mx);
	for(int i=1;i<=n;i++)
	{
		int op;
		cin>>op;
		if(op==0)
		{
			int k;
			cin>>k;
			int x=(k+last-1+Mx)%Mx+1;
			last=query(1,x);
			cout<<last<<endl;
		}
		else
		{
			int x0,y0,x1,y1;
			cin>>x0>>y0>>x1>>y1;
			x0=(x0+last-1+Mx)%Mx+1,x1=(x1+last-1+Mx)%Mx+1;
			y0=(y0+last-1+My)%My+1,y1=(y1+last-1+My)%My+1;
			tot++;
			if(x0>x1)swap(x0,x1),swap(y0,y1);
			if(x1==x0)a[tot].slope=0,a[tot].z=max(y0,y1);
			else a[tot].slope=(double)(y1-y0)/(double)(x1-x0),a[tot].z=(double)y1-(double)x1*a[tot].slope;	
			modify(1,x0,x1,tot);
		}
	}
	return 0;
}
