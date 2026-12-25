## 题意
平面最近点三元组。
## 分析
还是 CDQ 分治，先算出左一半和右一半的最近三元组，再考虑左边到右边的三角形：把到中线距离小于当前答案的一半的点加入集合（因为只有这些点可能会对答案产生贡献），对集合中的点排序，然后对集合中的点枚举求最小值（当然距离大于当前答案一半的也跳过）。可以画矩形用鸽巢原理证明这一部分的有效计算是常数。

所以瓶颈在于排序，这样直接排序复杂度 $O(n\log^2 n)$，归并排序即可 $O(n\log n)$，但是时限大没必要。
## 实现
```cpp
#include<bits/stdc++.h>
using namespace std;
const long double inf = 1e50;
const int N = 1e6 + 10;
int n,t;
struct node
{
	long double x,y;
}a[N],tmp[N];
bool cmpx(const node &a,const node &b)
{
	return a.x < b.x;
}
bool cmpy(const node &a,const node &b)
{
	return a.y < b.y;
}
long double dis(node a,node b)
{
	return sqrtl((a.x - b.x) * (a.x - b.x) + (a.y - b.y) * (a.y - b.y));
}
long double calc(int l,int r)
{
	if(r - l + 1 < 3) return inf;
	int mid = l + r >> 1,cnt = 0;
	long double ans = min(calc(l,mid),calc(mid + 1,r));
	for(int i = l; i <= r; i ++)
		if(fabsl(a[i].x - a[mid].x) <= ans / 2) tmp[++ cnt] = a[i];
	sort(tmp + 1,tmp + cnt + 1,cmpy);
	for(int i = 1; i <= cnt; i ++)
		for(int j = i + 1; j <= cnt; j ++)
		{
			if(fabsl(tmp[j].y - tmp[i].y) > ans / 2) break;
			for(int k = j + 1; k <= cnt; k ++)
			{
				if(fabsl(tmp[k].y - tmp[i].y) > ans / 2) break;
				ans = min(ans,dis(tmp[i],tmp[j]) + dis(tmp[j],tmp[k]) + dis(tmp[i],tmp[k]));
			}
		}
	return ans;
}
int main()
{
	int t;
	cin>>t;
	for(int id = 1; id <= t; id ++)
	{
		cin>>n;
		for(int i = 1; i <= n; i ++) scanf("%Lf%Lf",&a[i].x,&a[i].y);
		sort(a + 1,a + n + 1,cmpx);
		printf("Case #%d: %.6Lf\n",id,calc(1,n));
	}
	return 0;
}
```
