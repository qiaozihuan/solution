# 题意

给定 $n$ 个点，每个点坐标 $p_i$，有若干区间组成的区间集，区间两端必须在给定电上，支持两种操作：

1. 在区间集中加入一个区间。
2. 给定一个查询区间，选最短的区间包含查询区间但不被区间集中区间包含。

# 解法

设置线段树，维护以每个点为左端点时右端点的最小下标（或最大被禁用）与相应的最小长。

区间修改即 $[x,n]$ 元素对 $y$ 取较大，只对都小于 $y$ 的区间作覆盖，询问时取 $[1,x]$，对最小下标与 $y$ 的大小关系分类讨论，这样做可以在 $1$ 小时左右毫无压力地完成这道题。

# 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,segr[400009],segl[400009],mn[400009],p[400009];
void change(int k,int l,int r,int v){
	segl[k] = segr[k] = v;
	mn[k] = p[v + 1] - p[r];
}
void push_down(int k,int l,int r){
	int m = (l + r) >> 1;
	if(segl[k] > segl[k << 1])
		change(k << 1,l,m,segl[k]);
	if(segr[k] > segr[(k << 1) | 1])
		change((k << 1) | 1,m + 1,r,segr[k]);
}
void push_up(int k){
	segl[k] = segl[k << 1];
	segr[k] = segr[(k << 1) | 1];
	mn[k] = min(mn[k << 1],mn[(k << 1) | 1]);
}
void build(int k,int l,int r){
	if(l == r){
		segl[k] = segr[k] = l - 1;
		mn[k] = 0;
	}
	else{
		int m = (l + r) >> 1;
		build(k << 1,l,m);
		build((k << 1) | 1,m + 1,r);
		push_up(k);
	}
}
void add(int k,int l,int r,int x,int y){
	if(r < x || segl[k] >= y)
		return;
	if(l >= x && segr[k] < y){
		change(k,l,r,y);
		return;
	}
	push_down(k,l,r);
	int m = (l + r) >> 1;
	add(k << 1,l,m,x,y);
	add((k << 1) | 1,m + 1,r,x,y);
	push_up(k);
}
int query(int k,int l,int r,int x,int y){
	if(l > x)
		return 0x3f3f3f3f;
	if(r <= x && segl[k] >= y)
		return mn[k];
	if(r <= x && segr[k] < y)
		return p[y] - p[r];
	int m = (l + r) >> 1;
	push_down(k,l,r);
	return min(query(k << 1,l,m,x,y),query((k << 1) | 1,m + 1,r,x,y));
}
int main(){
	int t = 0;
	scanf("%d",&t);
	while(t--){
		scanf("%d %d",&n,&m);
		for(int i = 1; i <= n; i ++){
			scanf("%d",&p[i]);
		}
		p[n + 1] = 2000000009;
		bool flg = false;
		build(1,1,n);
		for(int i = 1; i <= m; i ++){
			int t,x,y;
			scanf("%d %d %d",&t,&x,&y);
			if(t == 1){
				add(1,1,n,x,y);
				if(x == 1 && y == n)
					flg = true;
			}
			else{
				if(flg)
					puts("-1");
				else
					printf("%d\n",query(1,1,n,x,y));
			}
		}
	}
}
```
