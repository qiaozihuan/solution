# 题目大意
有一个二维平面，找一个点使得它到平面内曼哈顿距离最远的点与曼哈顿距离最近的点的差最小值。
# 思路分析
曼哈顿距离：
$$
\operatorname{dis}(a,b)=|x_a-x_b|+|y_a-y_b|
$$
本题要处理二维的空间，而 K-D Tree 可以高效处理多维空间。  
# Solution
K-D Tree 的模板。  
求最远点时，剪枝的估价函数应该改为当前点到区间最远的顶点的曼哈顿距离。  
代码如下：
$$
\max(tr[cur].v[0]-tr[x].L[0],tr[x].U[0]-tr[cur].v[0])+\max(tr[cur].v[1]-tr[x].L[1],tr[x].U[1]-tr[cur].v[1])
$$
# 代码时间

```cpp
#include<bits/stdc++.h>
#define lc tr[x].l
#define rc tr[x].r
using namespace std;
const int N=1e5+10;
int n,K,cur,root;
int ans_max,ans_min=2e9,ans=2e9;
struct node{
	int l,r;
	int L[2],U[2],v[2];
	bool operator<(const node &b)const{
		return v[K]<b.v[K];
	}
}tr[N];

void pushup(int x)
{
	for(int i=0;i<2;i++)
	{
		tr[x].L[i]=tr[x].U[i]=tr[x].v[i];
		if(lc) tr[x].L[i]=min(tr[x].L[i],tr[lc].L[i]),tr[x].U[i]=max(tr[x].U[i],tr[lc].U[i]);
		if(rc) tr[x].L[i]=min(tr[x].L[i],tr[rc].L[i]),tr[x].U[i]=max(tr[x].U[i],tr[rc].U[i]);
	}
}

int build(int l,int r,int k)
{
	if(l>r) return 0;
	K=k;
	int mid=l+r>>1;
	nth_element(tr+l,tr+mid,tr+r+1);
	tr[mid].l=build(l,mid-1,k^1);
	tr[mid].r=build(mid+1,r,k^1);
	pushup(mid);
	return mid;
}
int dis(int x){return abs(tr[cur].v[0]-tr[x].v[0])+abs(tr[cur].v[1]-tr[x].v[1]);}//求曼哈顿距离

int dis_min(int x){return (!x)?2e9:max(tr[cur].v[0]-tr[x].U[0],0)+max(tr[x].L[0]-tr[cur].v[0],0)+max(tr[cur].v[1]-tr[x].U[1],0)+max(tr[x].L[1]-tr[cur].v[1],0);}//最近点估价函数

int dis_max(int x){return (!x)?0:max(tr[cur].v[0]-tr[x].L[0],tr[x].U[0]-tr[cur].v[0])+max(tr[cur].v[1]-tr[x].L[1],tr[x].U[1]-tr[cur].v[1]);}//最远点估价函数

void query_min(int x)
{
	if(!x) return;
	if(x!=cur) ans_min=min(ans_min,dis(x));
	int dl=dis_min(lc),dr=dis_min(rc);
	if(dl<dr)
	{
		if(dl<ans_min) query_min(lc);
		if(dr<ans_min) query_min(rc);
	}
	else
	{
		if(dr<ans_min) query_min(rc);
		if(dl<ans_min) query_min(lc);
	}
}

void query_max(int x)
{
	if(!x) return;
	if(x!=cur) ans_max=max(ans_max,dis(x));
	int dl=dis_max(lc),dr=dis_max(rc);
	if(dl>dr)
	{
		if(dl>ans_max) query_max(lc);
		if(dr>ans_max) query_max(rc);
	}
	else
	{
		if(dr>ans_max) query_max(rc);
		if(dl>ans_max) query_max(lc);
	}
}

int main()
{
	cin>>n;
	for(int i=1;i<=n;i++) cin>>tr[++cur].v[0]>>tr[cur].v[1];
	root=build(1,n,0);
	for(cur=1;cur<=n;cur++)
	{
		ans_min=2e9,ans_max=0;
		query_min(root);query_max(root);
		ans=min(ans,ans_max-ans_min);
	}
	cout<<ans;
	return 0;
}
```
建议完成 [P6247](https://www.luogu.com.cn/problem/P6247)。
