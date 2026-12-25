## _Description_

第一篇不给描述的题解，因为有[人](https://www.luogu.com.cn/user/304534)读错题了，哈哈。

## _Solution_

考虑每个时刻哪些人可以拿冠军。

首先每种能力值的第一肯定可以，加入当前候选集合。

接下来对于一个人 $x$，只要他在某一种能力值上排名小于另一个在当前集合中的人 $y$，那么他就可以加入集合。

因为 $y$ 可以是冠军，那么只要他打败除了 $x$ 的所有人，再被 $x$ 打败就可以让 $x$ 获胜。

模拟此过程是 $O(kn\log n)$ 的，其中 $k$ 是第二种事件的个数，可过 $51$ 分。

将上述过程放到 $3\times n$ 的矩阵中，发现最后的候选集合就是前 $c$ 列所包含的选手集合，且每个选手恰好出现 $3$ 次，那么只要找到最小的 $c$ 满足上述条件就能确定候选集合。

定义 $l_i$ 表示选手 $i$ 三种能力值中排名最小的排名，$r_i$ 为最大的排名。

将每个人看成 $(l_i,r_i)$ 的区间，那么就没有区间会跨过 $c$。

再定义 $p_i$ 表示满足 $l_j\le i$ 的 $j$ 的个数，$q_i$ 表示满足 $r_j\le i$ 的 $j$ 的个数。

那么 $p_c-q_c=0$，用线段树维护 $p_i-q_i$，线段树二分找到第一个 $p_i-q_i=0$ 的位置，由于 $p_i-q_i\ge0$，所以只要维护区间最小值即可。

当 $l_i$ 或 $r_i$ 更改时，修改一段后缀的 $p_i$ 或 $q_i$ 即可。

时间复杂度是 $O(q\log n)$ 的。

## _Code_

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ls x<<1
#define rs x<<1|1
int n,q,li;
int a[100010][5],pos[100010][5];
int l[100010],r[100010];
struct tree{
	int minn,tag;
}tr[400040];
void pushup(int x){
	tr[x].minn=min(tr[ls].minn,tr[rs].minn);
}
void lazy(int x,int v){
	tr[x].minn+=v;
	tr[x].tag+=v;
}
void pushdown(int x){
	if(!tr[x].tag) return ;
	lazy(ls,tr[x].tag);
	lazy(rs,tr[x].tag);
	tr[x].tag=0;
}
void update(int x,int l,int r,int L,int R,int v){
	if(l>=L&&r<=R) return lazy(x,v),void();
	pushdown(x);
	int mid=l+r>>1;
	if(L<=mid) update(ls,l,mid,L,R,v);
	if(R>=mid+1) update(rs,mid+1,r,L,R,v);
	pushup(x);
}
int query(int x,int l,int r){
	if(l==r) return l;
	pushdown(x);
	int mid=l+r>>1;
	if(tr[ls].minn==0) return query(ls,l,mid);
	return query(rs,mid+1,r);
}
void add(int x){
	update(1,1,n,l[x],n,1);
	update(1,1,n,r[x],n,-1);
}
void del(int x){
	update(1,1,n,l[x],n,-1);
	update(1,1,n,r[x],n,1);
}
void upd(int x){
		l[x]=min({pos[x][1],pos[x][2],pos[x][3]});
		r[x]=max({pos[x][1],pos[x][2],pos[x][3]});
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(nullptr);
	cin>>n>>q;
	for(int i=1;i<=3;i++){
		for(int j=1;j<=n;j++){
			cin>>a[j][i];
			pos[a[j][i]][i]=j;
		}
	}
	for(int i=1;i<=n;i++){
		upd(i);
		add(i);
	}
	li=query(1,1,n);
	while(q--){
		int opt,x,y,z;
		cin>>opt>>x;
		if(opt==1){
			if(l[x]<=li) cout<<"DA\n";
			else cout<<"NE\n";
		}else{
			cin>>y>>z;
			del(y),del(z);
			swap(pos[y][x],pos[z][x]);
			a[pos[y][x]][x]=y,a[pos[z][x]][x]=z;
			upd(y),upd(z);			
			add(y),add(z);
			li=query(1,1,n);
		}
	}
	return 0;
}
```
