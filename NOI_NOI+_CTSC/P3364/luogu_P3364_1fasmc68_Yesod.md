### 前置知识 K-D Tree
DP 方程很好想在这就不提及，直接讲述 K-D Tree 优化过程，先将等级从小到大排序。发现转移条件是相邻两个英雄满足 $ a_j \le s_i , w_j \le a_i $ ，一个典型的偏序问题,将每个英雄抽象成一个平面的点 $ (w_i,a_i) $ 点值为 $ dp_i $ 每次转移就是在矩阵 $ [(-\infty , -\infty) , (a_i , s_i)] $ 内查找最大值，然后将最大值加1插入至该点内。
### code
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
int n,m,z[N],q,po[2],po1[2],root,res,ans;
struct node{
	int x[2],z,mxz,mn[2],mx[2],l,r,fa;
}kd[N];
struct node1{
	int p,x,y,z;
}a[N];
bool cmp(node1 i,node1 j)
{
	return i.p<j.p;
}
bool cmp1(int i,int j)
{
	return kd[i].x[q]<kd[j].x[q];
}
inline void gx(int i)
{
	for(int j=0;j<2;++j)
	{
		kd[i].mn[j]=kd[i].mx[j]=kd[i].x[j];
		if(kd[i].l) kd[i].mn[j]=min(kd[kd[i].l].mn[j],kd[i].mn[j]),kd[i].mx[j]=max(kd[kd[i].l].mx[j],kd[i].mx[j]);
		if(kd[i].r) kd[i].mn[j]=min(kd[kd[i].r].mn[j],kd[i].mn[j]),kd[i].mx[j]=max(kd[kd[i].r].mx[j],kd[i].mx[j]);
	}
} 
int build(int l,int r,int id)
{
	if(l>r) return 0;
	int mid=(l+r)/2;
	q=id,nth_element(z+l,z+mid,z+r+1,cmp1);
	int k=z[mid];
	kd[k].l=build(l,mid-1,id^1),kd[k].r=build(mid+1,r,id^1);
	kd[kd[k].l].fa=kd[kd[k].r].fa=k;
	gx(k);
	return k;
}
void cz(int i)
{
	if(!i||res>=kd[i].mxz) return;
	int k=0;
	for(int j=0;j<2;++j) k|=(!(po[j]<=kd[i].mn[j]&&kd[i].mx[j]<=po1[j]));
	if(!k)
	{
		res=kd[i].mxz;
		return;
	}
	for(int j=0;j<2;++j) if(po[j]>kd[i].mx[j]||kd[i].mn[j]>po1[j]) return;
	k=0;
	for(int j=0;j<2;++j) k|=(!(po[j]<=kd[i].x[j]&&kd[i].x[j]<=po1[j]));
	if(!k)
		res=max(res,kd[i].z);
	cz(kd[i].l),cz(kd[i].r);
}
void pushup(int i)
{
	if(!i) return;
	kd[i].mxz=max(kd[kd[i].l].mxz,max(kd[i].mxz,kd[kd[i].r].mxz));
	pushup(kd[i].fa);
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;++i)
		cin>>a[i].p>>a[i].x>>a[i].y>>a[i].z;
	sort(a+1,a+n+1,cmp);
	for(int i=1;i<=n;++i)
		z[i]=i,kd[i]={a[i].y,a[i].z,0};
	root=build(1,n,0);//建树
	po[0]=-1e9,po[1]=-1e9;
	for(int i=1;i<=n;++i)
	{
		po1[0]=a[i].z;
		po1[1]=a[i].x;
		res=0;
		cz(root);//查询
		++res;
		kd[i].z=res;
		kd[i].mxz=max(kd[i].mxz,res);
		pushup(i);//插入点值
		ans=max(ans,res);
	}
	cout<<ans;
	return 0;
  }
