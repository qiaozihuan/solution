感觉挺高质一题，当然也有可能是阿凉菜菜。

写篇题解当作攒 rp 了，s 组一定要一等啊啊！

## 思路
如果没有修改，$O(n)$ 的 dp 是十分显然的。具体地，如果要将一个数加入当前区间，当其对 $minn$ 或 $maxn$ 有贡献时才应当扩展区间，否则从 $r+1$ 起另开一区间一定不劣。进一步推断会发现，当区间形成单调递增或递减时为最优解。

我们发现，如果两个区间需要合并，那么一定要符合单调性，其实只与差值有关。于是我们可以将原数组转成差分数组即可，注意此时的差分数组只有下标 $2\sim n$ 有效（默认从 $1$ 开始）。于是问题变成了单点修改差分数组，区间查询整个数组的结果。你发现这个问题很线段树，而线段树的时间复杂度通过本题绰绰有余。

我们考虑如何维护合并。这里可以粗略分为两个大类讨论：两个区间合并后形成一个大合法区间，那么我们只需要将左区间末和右区间初的差值加上即可；对于两个区间无法合并成大合法区间的情况，我们考虑将其拆开，但这就要涉及到边界值选或不选的情况，如果不理解这里的可以手玩一下。发现状态至多四个，不妨直接枚举。具体地，我们设 $maxn[0/1][0/1]$ 为不选/选左端点且不选/选右端点的情况下的最大值，合并时只需要比较一下怎么划分值大即可。

特别地，对于 $2\sim n$ 这个区间，选择左端点与右端点一定不劣，因此我们输出时不需要判断。

## 代码
大体思路就是这样，有不清楚的地方可以结合注释理解。
```cpp
#include<cmath>
#include<iostream>
#define lc p<<1
#define rc p<<1|1
#define int long long
#define mid (tr[p].l+tr[p].r)/2
using namespace std;
const int N=2e5+5;
struct Tr{
	int l,r,maxn[2][2];
}tr[N<<2];
int n,q,num[N],dis[N];
void pushup(int p){
	for(int i=0;i<=1;i++){
		for(int j=0;j<=1;j++){
			if(dis[tr[lc].r]*dis[tr[rc].l]<0)
				tr[p].maxn[i][j]=max(tr[lc].maxn[i][0]+tr[rc].maxn[1][j],//讨论中间点归左/右区间谁更优 
									 tr[lc].maxn[i][1]+tr[rc].maxn[0][j]);
			else tr[p].maxn[i][j]=tr[lc].maxn[i][1]+tr[rc].maxn[1][j];
		}
	}
}
void build(int l,int r,int p){
	tr[p]={l,r};
								//注意这里要使用绝对值 
	if(l==r) return void(tr[p].maxn[1][1]=abs(dis[l]));
	build(l,mid,lc);build(mid+1,r,rc);
	pushup(p);
}
void update(int a,int p){
	if(tr[p].l==tr[p].r) return void(tr[p].maxn[1][1]=abs(dis[tr[p].l]));
	if(a<=mid) update(a,lc);
	else update(a,rc);
	pushup(p);
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>q;int l,r,x;
	for(int i=1;i<=n;i++) cin>>num[i];
	for(int i=2;i<=n;i++) dis[i]=num[i]-num[i-1];
	if(n>1) build(2,n,1);//差分数组下标从2开始 
	while(q--){
		cin>>l>>r>>x;
		if(l>1) dis[l]+=x,update(l,1);
		if(r<n) dis[r+1]-=x,update(r+1,1);
		cout<<tr[1].maxn[1][1]<<endl; 
	}
	return 0;
}
```
