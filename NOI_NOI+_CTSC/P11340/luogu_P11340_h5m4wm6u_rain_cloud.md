# P11340
## [题目](https://www.luogu.com.cn/problem/P11340)
## solve
此题可以发现其实求的是对于这三个数列，求一个前缀使这个前缀在三个数列中的数字集合相同。在这个前缀中的所有选手都是有可能夺冠的。

至于交换操作，我们可以用区间数据结构对其进行维护。

以下是较方便的维护方法之一。

首先，我们把一名选手在不同地图的排名范围看作一个区间。具体维护方法是我们可以引入 $f(i)=\sum_{j=1}^{i}{[l_j\le i]}$ 和 $g(i)=\sum_{j=1}^{i}{[r_j\le i]}$，再令 $p(i)=f(i)-g(i)$。

由题目区间性质可以知道 $p(i)\ge 0$，实际上我们是在去找第一个 $i$ 使得 $p(i)=0$ 用线段树去维护这个东西，在线段树上面二分找就行。

我当时想了半天怎么去找第一个位置，其实很简单，就是在线段树上维护区间最小值，看哪一段区间最小值是零，就去递归找哪一段。

交换操作也很简单，转化为区间加减打懒标记就可以啦。

总体时间复杂度为 $O(n\log n)$ 级别，可以通过此题。

最后，愉快地奉上我的~~丑陋的~~代码。

## code
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,q,a[5][100007],lx[100007],rx[100007];
struct tree{
	int tag,minn;
}tr[400007];//懒标记和区间最值
void pd(int now){
	tr[now*2].tag+=tr[now].tag;
	tr[now*2+1].tag+=tr[now].tag;
	tr[now*2].minn+=tr[now].tag;
	tr[now*2+1].minn+=tr[now].tag;
	tr[now].tag=0;
}//下放标记
void pu(int now){
	tr[now].minn=min(tr[now*2+1].minn,tr[now*2].minn);
}//更新/合并信息
void add(int now,int l,int r,int L,int R,int k){
	if(L<=l&&r<=R){
		tr[now].tag=tr[now].tag+k;
		tr[now].minn=tr[now].minn+k;
	}else{
		pd(now);
		int mid=(l+r)/2;
		if(L<=mid) add(now*2,l,mid,L,R,k);
		if(R>mid) add(now*2+1,mid+1,r,L,R,k);
		pu(now);
	}
}//递归区间修改
int query(int now,int l,int r){
	if(l==r) return l;
	int mid=(l+r)/2;
	pd(now);
	if(tr[now*2].minn==0) return query(now*2,l,mid);
	else return query(now*2+1,mid+1,r);//哪里有0去找哪里，左孩子优先递归
}
int main(){
	cin>>n>>q;
	for(int i=1;i<=3;i++){
		for(int j=1;j<=n;j++){
			int x;
			cin>>x;
			a[i][x]=j;
		}
	}
	for(int i=1;i<=n;i++){
		lx[i]=min(a[1][i],min(a[2][i],a[3][i]));
		rx[i]=max(a[1][i],max(a[2][i],a[3][i]));//求出选手区间范围
		add(1,1,n,lx[i],n,1);
		add(1,1,n,rx[i],n,-1);//加入数据结构
	}
	while(q--){
		int opt;
		cin>>opt;
		if(opt==1){
			int x;
			cin>>x;
			int L=query(1,1,n);
			if(lx[x]<=L){
				cout<<"DA\n";
			}else cout<<"NE\n";//看看是不是在当前前缀
		}else{
			int p,x,y;
			cin>>p>>x>>y;
			add(1,1,n,lx[x],n,-1);
			add(1,1,n,rx[x],n,1);
			add(1,1,n,lx[y],n,-1);
			add(1,1,n,rx[y],n,1);//删除原来的区间
			swap(a[p][x],a[p][y]);//修改交换
			lx[x]=min(a[1][x],min(a[2][x],a[3][x]));
			rx[x]=max(a[1][x],max(a[2][x],a[3][x]));
			lx[y]=min(a[1][y],min(a[2][y],a[3][y]));
			rx[y]=max(a[1][y],max(a[2][y],a[3][y]));//求出新区间
			add(1,1,n,lx[x],n,1);
			add(1,1,n,rx[x],n,-1);
			add(1,1,n,lx[y],n,1);
			add(1,1,n,rx[y],n,-1);//加入新区间
		}
	}
	return 0;
}
```

码字不易，给个赞吧！有不严谨或不清楚的地方欢迎指出！
