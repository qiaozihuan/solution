### Solution

令 $s_i=\sum\limits_{j=1}^{i}{a_j}$，容易发现取走 $n$ 件物品时答案必为 $s_n$，这启发我们倒序处理，每次少取走一件物品并更新答案。

令初始承重为 $c$，考虑 $a_i$ 何时满足在剩余物品中，仅有 $a_i$ 无法被取：

- $s_{i-1}\le c$（$1$ 至 $i-1$ 物品能被取）

- $s_i>c$（$i$ 物品无法被取）

- $s_n-a_i\le c$（$i+1$ 至 $n$ 物品能被取）

容易发现 $s_n-a_i>s_{i-1}$，也就是第三条限制严于第一条，至此我们得到：$s_n-a_i\le c<s_i$。

由此推出 $i$ 的限制：$s_n-s_i-a_i<0$。

题目要求出 $c_{\min}$，也就是 $\min\limits_{s_n-s_i-a_i<0}\{s_n-a_i\}=s_n-\max\limits_{s_n-s_i-a_i<0}\{a_i\}$。

在取走对应的 $i$ 号物品后，$s$ 数组要进行更改，具体表现为两点：

- 对于 $j\in[1,i-1]$ 的 $s_n-s_j-a_j$ 降低 $a_i$，满足 $s_n-s_i-a_i<0$ 的决策集合扩大。

- $s_n\leftarrow s_n-a_i$（用于计算 $c_{\min}$）。

题意转化完毕，现在考虑怎么维护这个东西。

对于 $c_{\min}$ 的求解，可以直接使用一个大根堆，将合法的 $i$ 对应的贡献塞到里面即可。

删除操作则可以考虑使用平衡树或者线段树维护 $s_n-s_i-a_i$ 的值。假设处于堆顶的位置为 $t$，$[1,t-1]$ 的区间减去 $a_t$ 前，先查询区间内是否存在值小于 $a_t$，这代表着此位置在执行此次操作后会被加入决策中。

若存在，则将此位置加入堆中，并将此位置的 $s_n-s_i-a_i$ 设为一个极大值，避免影响后续判断。重复此操作直至区间内不存在值小于 $a_t$，最后再执行区间减操作。

每个数最多加入堆 $1$ 次，均摊下来是 $O(n\log n)$ 的，线段树的部分同理。

总体时间复杂度 $O(n \log n)$。

### Code


```cpp
#include<bits/stdc++.h>
#define int long long
#define INF 1e18
#define N 1000005
using namespace std;
struct tree{
	int lz,v,vp;
}t[N<<1];
struct node{
	int val,id;
	bool operator<(const node& a)const{
		return val<a.val;
	}
};
int n,a[N],s[N],ans[N],tot;
priority_queue<node>q;
void push_up(int p){
	if(t[p<<1].v<t[p<<1|1].v) t[p].v=t[p<<1].v,t[p].vp=t[p<<1].vp;
	else t[p].v=t[p<<1|1].v,t[p].vp=t[p<<1|1].vp;
}
void push_down(int p){
	t[p<<1].v+=t[p].lz,t[p<<1].lz+=t[p].lz;
	t[p<<1|1].v+=t[p].lz,t[p<<1|1].lz+=t[p].lz;
	t[p].lz=0;
}
void add(int p,int l,int r,int L,int R,int v){
	if(L<=l&&r<=R){
		t[p].lz+=v,t[p].v+=v;
		if(l==r) t[p].vp=l;
		return;
	}
	push_down(p);
	int mid=l+r>>1;
	if(L<=mid) add(p<<1,l,mid,L,R,v);
	if(R>mid) add(p<<1|1,mid+1,r,L,R,v);
	push_up(p);
}
tree query(int p,int l,int r,int L,int R){
	if(L<=l&&r<=R) return t[p];
	push_down(p);
	int mid=l+r>>1; tree ls,rs,res;
	if(L<=mid) ls=query(p<<1,l,mid,L,R);
	if(R>mid) rs=query(p<<1|1,mid+1,r,L,R);
	if(L>mid) return rs;
	if(R<=mid) return ls;
	if(ls.v<rs.v) res.v=ls.v,res.vp=ls.vp;
	else res.v=rs.v,res.vp=rs.vp;
	return res;
}
signed main(){
	ios::sync_with_stdio(false);
	cin>>n,tot=n;
	for(int i=1;i<=n;i++) cin>>a[i],s[i]=s[i-1]+a[i];
	ans[tot]=s[n];
	for(int i=1,tmp;i<=n;i++){
		tmp=s[n]-s[i]-a[i];
		if(tmp<0) q.push(node{a[i],i}),add(1,1,n,i,i,INF);
		else add(1,1,n,i,i,tmp);
	}
	while(tot!=1){
		node g=q.top(); q.pop();
		tot--,ans[tot]=ans[tot+1]-g.val;
		while(true){
			tree tmp=query(1,1,n,1,g.id);
			if(tmp.v>=g.val) break;
			q.push(node{a[tmp.vp],tmp.vp});
			add(1,1,n,tmp.vp,tmp.vp,INF);
		}
		add(1,1,n,1,g.id,-g.val);
	}
	for(int i=1;i<=n;i++) cout<<ans[i]<<" ";
	return 0;
}
```
