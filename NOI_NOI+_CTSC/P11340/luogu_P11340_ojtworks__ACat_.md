# 题意大意
给出三种赛场中 $n$ 个人的能力排名。每次可以选择两名未被淘汰的选手和一个赛场，在该赛场中能力较弱的选手会被淘汰。经过 $n-1$ 轮比赛后，剩下的最后一人即为胜者。现有两种操作：
* 操作一：给出一个数 $X$，询问 $X$ 是否有可能成为胜者。
* 操作二：给出三个数 $P,A,B$，交换第 $P$ 种赛场中排名为 $A$ 和 $B$ 的选手。


# 解题思路
首先思考哪些选手有可能成为胜者。三种赛场中各自排名第一的选手，显然都可以成为胜者。

进一步推导可得出：若选手 $i$ 能成为胜者，设其在三种赛场的排名分别为 $P_{i,1}, P_{i,2}, P_{i,3}$。若存在另一名选手 $j$，满足 $P_{j,1} < P_{i,1}$、$P_{j,2} < P_{i,2}$ 或 $P_{j,3} < P_{i,3}$ 中的任意一个条件，则选手 $j$ 也能成为胜者。

若直接暴力模拟这一过程，时间复杂度为 $O(kn\log_2n)$，无法通过所有测试用例。

此时我们不妨引入一个概念：设所有胜者的最差排名为第 $k$ 名。通过分析样例可发现，排名在 $k$ 以内的选手均为胜者，胜者集合形成一个 $3 \times k$ 的矩形前缀。这一猜想可通过反证法证明：若胜者集合未形成 $3 \times k$ 的前缀，则必然存在一名排名在 $k$ 之外的选手成为胜者，而根据此前推导，该选手对应的排名更优的选手也应是胜者，与“**最差排名**为 $k$”矛盾。


## 如何维护胜者集合
我们将每名选手的三个排名转化为一个区间，区间的左端点为该选手三个排名中的最小值（**最好排名**），右端点为三个排名中的最大值（**最差排名**）。由于胜者集合是 $3 \times k$ 的前缀，所有胜者对应的区间都不会跨过 $k$，因此只需找到第一个未被任何区间覆盖的位置，该位置即为 $k+1$，$k$ 就是胜者的最差排名。

具体维护方式如下：
* 使用线段树维护区间覆盖情况，对每个区间覆盖的位置加 $1$。
* 初始化时，对所有选手的区间执行上述覆盖操作。  
* 查询时，找到线段树中第一个值为 $0$ 的位置，该位置即为 $k+1$，因此 $k$ 等于该位置减 $1$。
* 判断某选手是否为胜者时，只需检查该选手的最差排名（区间右端点）是否小于等于 $k$。

**注意**：为避免两个不相交的区间被误判为连续覆盖，需对区间的左右端点进行转换，转换公式为：左端点 $= 2 \times$ 原左端点 $- 1$，右端点 $= 2 \times$ 原右端点 $- 1$。

最终时间复杂度为 $O(q\log_2n)$。
# 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+100;
struct node{
	int s,id;
};
node t[4*N];
int add[4*N];
int n,q;
int a[N][4],rk[N][4];
void push(int v){
	int L=v*2,R=v*2+1;
	t[L].s+=add[v],t[R].s+=add[v];
	add[L]+=add[v],add[R]+=add[v];
	add[v]=0;
}
node combine(node x,node y){
	if(x.s<=y.s) return x;
	return y;
}
void build(int v,int tl,int tr){
	if(tl==tr) t[v]={0,tl};
	else{
		int tm=(tl+tr)>>1,L=v*2,R=v*2+1;
		build(L,tl,tm),build(R,tm+1,tr);
		t[v]=combine(t[L],t[R]);
	}
}
void update(int v,int tl,int tr,int l,int r,int val){
	if(l>r) return ;
	if(tl==l&&tr==r) t[v].s+=val,add[v]+=val;
	else{
		push(v);
		int tm=(tl+tr)>>1,L=v*2,R=v*2+1;
		update(L,tl,tm,l,min(r,tm),val);
		update(R,tm+1,tr,max(l,tm+1),r,val);
		t[v]=combine(t[L],t[R]);
	}
}
int Min(int a[4]){
	return min(a[1],min(a[2],a[3]))*2-1;
}
int Max(int a[4]){
	return max(a[1],max(a[2],a[3]))*2-1;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>q;
	for(int s=1;s<=3;s++)s'f
		for(int i=1;i<=n;i++) cin>>rk[i][s],a[rk[i][s]][s]=i;
	build(1,1,2*n);
	for(int i=1;i<=n;i++)
		update(1,1,2*n,Min(a[i]),Max(a[i]),1);
	for(int i=1;i<=q;i++){
		int op,p,A,B,x;
		cin>>op;
		if(op==1){
			cin>>x;
			if(t[1].s||t[1].id>=Min(a[x]))
				cout<<"DA\n";
			else cout<<"NE\n";
		}else{
			cin>>p>>A>>B;
			update(1,1,2*n,Min(a[A]),Max(a[A]),-1);
			update(1,1,2*n,Min(a[B]),Max(a[B]),-1);
			swap(a[A][p],a[B][p]);
			update(1,1,2*n,Min(a[A]),Max(a[A]),1);
			update(1,1,2*n,Min(a[B]),Max(a[B]),1);
		}
	}
	return 0;
}
```
