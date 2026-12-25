## 前言
参考了 [这篇文章](https://www.luogu.com.cn/article/jjc42p0y)，根据我自己做题和看题解时卡住的点，对 dp 的逻辑和线段树进行的操作进行了一点补充。个人认为我的码风比较正一点。
## 思路
### 化简 dp 转移
（这一段与参考文章基本相同，看过的可以跳过）  
对于第 $i$ 位，在第 $i$ 位操作了 $j$ 次的最优解表示为 $dp_{i,j}$，有以下公式： 
$$dp_{i,j}=\max {dp_{i-1,k}-\max(0,j-k) \times m + b_i \times [a_i \le j]}$$  
对 $j$ 和 $k$ 分类讨论：  
- $j \geq a_i$，$k \geq a_i$，要让 $\max (0,j-k) \times m$ 这项尽可能小，所以让 $j \le k$，又因为 $j$ 越大越优，所以 $j=k$，不变。
- $j \geq a_i$，$k < a_i$，$j$ 越小越优，只更新 $j=a_i$ 即可。
- $j \le a_i$，$k \geq a_i$，$j$ 越大越优，只更新 $j=a_i$ 即可。
- $j \le a_i$，$k \le a_i$，同第一点。

综上，只更新 $a_i,a_{i-1}$ 即可。
发现 $a_i$ 比较大，会取到 $10^9$，于是考虑离散化。然后因为对每个 $i$ 都建一棵线段树的话空间不够，可以将 dp 数组（线段树）滚动（类似 01 背包），于是只需要维护两棵树：$dp_i$ 和 $dp_i+m \times h_i$（$h_i$ 是离散化后第 $i$ 个点对应的值）。
## 代码
个人习惯，把单点修改写成了区间修改的形式。  
$tr_1$ 存的是 $dp_{i,j}$，$tr_2$ 存的是 $dp_{i,j}+m \times j$，这里的 $j$ 都是线段树下标在离散化数组中对应的值。  
单点修改是滚动的转移，区间修改是因为 $j \geq a_i$ 时士兵 $i$ 一定被杀，收益加上 $b_i$。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+5;
const long long INF=1e18;
int n,m;
int a[N],b[N];
vector<long long>h;
int get_id(int x) {
	return lower_bound(h.begin(),h.end(),x)-h.begin();
}
struct linetree {
	struct node {
		int l,r;
		long long data,tag;
	} tree[N<<3];
	#define ls (pos<<1)
	#define rs (pos<<1|1)
	void push_up(int pos) {
		tree[pos].data=max(tree[ls].data,tree[rs].data);
	}
	void push_down(int pos) {
		long long k=tree[pos].tag;
		tree[pos].tag=0;
		if(k==0)return;
		tree[ls].data+=k;
		tree[rs].data+=k;
		tree[ls].tag+=k;
		tree[rs].tag+=k;
	}
	void build(int pos,int l,int r,int op) {
		tree[pos].l=l,tree[pos].r=r;
		tree[pos].tag=0;
		if(l==r) {
			tree[pos].data=(op==2?0:-m*h[l]);
			return;
		}
		int mid=(l+r)>>1;
		build(ls,l,mid,op);
		build(rs,mid+1,r,op);
		push_up(pos);
	}
	void updata(int pos,int l,int r,long long k) {
		if(l<=tree[pos].l&&tree[pos].r<=r) {
			tree[pos].data+=k;
			tree[pos].tag+=k;
			return;
		}
		push_down(pos);
		int mid=(tree[pos].l+tree[pos].r)>>1;
		if(l<=mid)updata(ls,l,r,k);
		if(r>mid)updata(rs,l,r,k);
		push_up(pos);
	}
	long long query(int pos,int l,int r) {
		if(l<=tree[pos].l&&tree[pos].r<=r) {
			return tree[pos].data;
		}
		int mid=(tree[pos].l+tree[pos].r)>>1;
		long long ans=-INF;
		push_down(pos);
		if(l<=mid)ans=max(ans,query(ls,l,r));
		if(r>mid)ans=max(ans,query(rs,l,r));
		return ans;
	}
};
linetree tr_1,tr_2;
void solve() {
	cin>>n>>m;
	for(int i=1; i<=n; i++)cin>>a[i]>>b[i];
	h.clear();
	h.push_back(0);
	for(int i=1; i<=n; i++)h.push_back(a[i]),h.push_back(a[i]-1);
	sort(h.begin(),h.end());
	h.erase(unique(h.begin(),h.end()),h.end());
	int mx_k=h.size()-1;
	tr_1.build(1,0,mx_k,1),tr_2.build(1,0,mx_k,2);
	for(int i=1; i<=n; i++) {
		int k = get_id(a[i]);
		int km1 = get_id(a[i] - 1);
		long long X = tr_1.query(1, km1, mx_k);
		long long Y = tr_2.query(1, 0, k);
		tr_1.updata(1, km1, km1, X - tr_1.query(1, km1, km1));
		tr_2.updata(1, km1, km1, X + 1LL * m * h[km1] - tr_2.query(1, km1, km1));
		tr_1.updata(1, k, k, Y - 1LL * m * a[i] - tr_1.query(1, k, k));
		tr_2.updata(1, k, k, Y - tr_2.query(1, k, k));
		tr_1.updata(1, k, mx_k, b[i]);
    	tr_2.updata(1, k, mx_k, b[i]);
	}
	cout<<tr_1.query(1,0,mx_k)<<endl;
}
int t;
int main() {
	cin>>t;
	while(t--)solve();
	return 0;
}
```
