分享一个代码清新常数又比较小的树状数组套树状数组做法。

## 题意

给定 $n$ 个初始点、一个长为 $n$ 的序列 $A$ 和 $q$ 次询问，每次询问可能是以下两种：

- 插入一个新点 $(x,k)$ 并将 $a_x$ 修改为 $k$；

- 查询与点 $(x,a_x)$ 的曼哈顿距离 $\le{}k$ 的点的数量。

## 解法

注意到曼哈顿距离与闵氏距离的等距线相似（都是正方形），我们可以考虑把曼哈顿距离转化成闵氏距离。

更确切的说，对于原坐标系上的点 $(x,y)$，我们可以在新坐标系上将其转换为 $(x+y,x-y)$；然后，对于询问，我们在新坐标系上数出一个边长为 $k$ 的正方形中的点权总和即可。

这就是一个裸的动态二维数点（三位偏序）问题，使用树套树解决即可。

## AC Code

使用了树状数组套树状数组的实现。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define lowbit(_x) ((_x)&-(_x))

constexpr int N=2e5+9,recon_lim=512,ofs_x=2,ofs_y=1e5+3; //动态重构的实现，记得把 N 开到两倍
int n,q,a[N];
bitset<N> has_recon;
vector<int> tr[N];

void move_coord(int& x,int& y){ //坐标系转换
	int tx=x+y+ofs_x;
	int ty=x-y+ofs_y;
	x=tx;
	y=ty;
}
void insert(int x,int y){
	for(;x<N;x+=lowbit(x)){
		auto &cur=tr[x];
		if(has_recon[x]){
			for(int i=y;i<N;i+=lowbit(i)) cur[i]++;
		}
		else{
			cur.insert(upper_bound(cur.begin(),cur.end(),y),y);
			if(cur.size()<recon_lim) continue;
			has_recon[x]=1;
			vector<int> tmp(N);
			swap(cur,tmp);
			for(auto& at:tmp){
				for(;at<N;at+=lowbit(at)) cur[at]++;
			}
		}
	}
}
void clip(int &x){ //防越界
	if(x<0) x=0;
	if(x>=N) x=N-1;
}
int sum(int x,int y){
	clip(x);
	clip(y);
	int res=0;
	for(;x;x-=lowbit(x)){
		auto &cur=tr[x];
		if(has_recon[x]){
			for(int i=y;i;i-=lowbit(i)) res+=cur[i];
		}
		else res+=upper_bound(cur.begin(),cur.end(),y)-cur.begin();
	}
	return res;
}
int range_sum(int x_1,int x_2,int y_1,int y_2){
	return sum(x_2,y_2)-sum(x_1-1,y_2)-sum(x_2,y_1-1)+sum(x_1-1,y_1-1);
}

signed main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		int x=i,y=a[i];
		move_coord(x,y);
		insert(x,y);
	}
	while(q--){
		int x,k;
		string opt;
		cin>>opt>>x>>k;
		if(opt[0]=='M'){
			a[x]=k;
			move_coord(x,k);
			insert(x,k);
		}
		else{
			int y=a[x];
			move_coord(x,y);
			cout<<range_sum(x-k,x+k,y-k,y+k)<<'\n';
		}
	}
	return 0;
}
```

## 时空复杂度分析

时间复杂度 $O(n\log^2{}n)$，空间复杂度 $O(n\log{}n)$；常数应该与 `recon_lim` 有关。
