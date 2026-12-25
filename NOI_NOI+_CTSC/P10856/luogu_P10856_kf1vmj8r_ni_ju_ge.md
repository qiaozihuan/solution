[题目传送门](https://www.luogu.com.cn/problem/P10856)

人傻常数大，喜提最劣解。
## 思路
注意到第一个操作具有结合律，因此可以将问题转化为给定 $x$，令 $a'_i=a_{i\oplus x}$，求 $a'_{l\sim r}$ 中的不同颜色段数。

先考虑 $x=0$（Subtask 2）时该怎么做。先建一颗线段树，现在 $pos$ 的左右儿子上的答案已经计算完，考虑 $pos$ 的答案怎么算。发现可以直接将两个儿子的答案相加，若中点两边的点颜色相同，将答案减一即可。可以直接保存区间两端的 $a_i$ 方便查询。

接下来要进一步解决 $x\not= 0$ 的情况。注意到由于 $n=2^k$ 所以此时的线段树相当于一棵 01trie。到第 $i$ 层时往左儿子/右儿子走就相当于查询编号在二进制下从高到低第 $i$ 位为 $0/1$ 的点。那么若 $x$ 的这一位为 $1$，就相当于换为另一个儿子继续查询。因此对于区间长为 $2^l$ 的节点，对它有效的 $x$ 只有 $2^l$ 个（因为只有 $x$ 的后 $l$ 位的取值会影响查询的顺序），所以可以将这 $2^l$ 种取值的答案在预处理时求出来，查询的时候若该节点恰好被包含直接返回对应 $x$ 的答案即可（若不恰好包含，则依据上文决定是否交换左右儿子，然后继续递归查询）。

线段树共有 $\log n$ 层，每一层节点遍历的取值个数之和均为 $n$，那么预处理的复杂度为 $O(n\log n)$；查询的复杂度为 $O(m\log n)$，总时间复杂度为 $O(n\log n+m\log n)$。
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+5;
struct seq {
	int l,r,dif;//l,r 是左右端点颜色，dif 是不同个数
};
struct node {//线段树
	int l,r;
	vector<seq> res;
} tr[N*4];
int t,k,m,n;
int l,r,x,lst,xx,opt,a[N],px;
void build(int pos,int l,int r) {
	tr[pos].l=l,tr[pos].r=r;
	if(l==r) {
		tr[pos].res.push_back({a[l],a[r],1});
		return;
	}
	int mid=(l+r)/2;
	build(pos*2,l,mid);build(pos*2+1,mid+1,r);
	for(int i=0;i<=r-l;i++) {//预处理对应每种 x 的答案
		if(i<(r-l+1)/2) {
			int l1=tr[pos*2].res[i].l,r1=tr[pos*2].res[i].r;
			int l2=tr[pos*2+1].res[i].l,r2=tr[pos*2+1].res[i].r;
			int sdif=tr[pos*2].res[i].dif+tr[pos*2+1].res[i].dif;
			if(r1==l2) sdif--;
			tr[pos].res.push_back({l1,r2,sdif});
		} else {
			int p=(i^((r-l+1)>>1));
			int l1=tr[pos*2+1].res[p].l,r1=tr[pos*2+1].res[p].r;
			int l2=tr[pos*2].res[p].l,r2=tr[pos*2].res[p].r;
			int sdif=tr[pos*2+1].res[p].dif+tr[pos*2].res[p].dif;
			if(r1==l2) sdif--;
			tr[pos].res.push_back({l1,r2,sdif});
		}
	} 
}
seq sch(int pos,int l,int r,int w,int px) {
	if(tr[pos].l>r||tr[pos].r<l) return {-1,-1,0};
	if(tr[pos].l>=l&&tr[pos].r<=r) {
		if(tr[pos].l==tr[pos].r) return tr[pos].res[0];
		else return tr[pos].res[px&((1<<(w+1))-1)];
	}
	int mid=(tr[pos].l+tr[pos].r)/2,ll,rr;
	if((px>>w)&1) {//交换左右儿子
		tr[pos*2+1].l=tr[pos].l,tr[pos*2+1].r=mid;
		tr[pos*2].l=mid+1,tr[pos*2].r=tr[pos].r;//交换左右儿子的区间
		int sdif=0;
		seq ls=sch(pos*2+1,l,r,w-1,px);//原本应该查询 pos*2，由于交换了，所以查询 pos*2+1，下同
		seq rs=sch(pos*2,l,r,w-1,px);
		sdif=ls.dif+rs.dif;//直接将答案相加
		if(ls.r==rs.l&&ls.r!=-1) sdif--;//相同则将答案减一
		tr[pos*2].l=tr[pos].l,tr[pos*2].r=mid;
		tr[pos*2+1].l=mid+1,tr[pos*2+1].r=tr[pos].r;
		ll=ls.l,rr=rs.r;
		if(rr==-1) rr=ls.r;
		if(ll==-1) ll=rs.l;//注意若只有一边在查询区间内，返回的左右端点应该都属于这一边
		return {ll,rr,sdif};
	} else {
		tr[pos*2].l=tr[pos].l,tr[pos*2].r=mid;
		tr[pos*2+1].l=mid+1,tr[pos*2+1].r=tr[pos].r;
		int sdif=0;
		seq ls=sch(pos*2,l,r,w-1,px);
		seq rs=sch(pos*2+1,l,r,w-1,px);
		sdif=ls.dif+rs.dif;
		if(ls.r==rs.l&&ls.r!=-1) sdif--;
		ll=ls.l,rr=rs.r;
		if(rr==-1) rr=ls.r;
		if(ll==-1) ll=rs.l;
		return {ll,rr,sdif};
	}
}
int main() {
	cin>>t>>k>>m;
	n=(1<<k);
	for(int i=0;i<n;i++) cin>>a[i];
	build(1,0,n-1);
	for(int i=1;i<=m;i++) {
		cin>>opt;
		if(opt==1) {
			cin>>xx;
			x=(x^xx^(t*lst));
		} else {
			cin>>l>>r;
			l^=(t*lst);r^=(t*lst);
			if(l>r) swap(l,r);
            lst=sch(1,l,r,k-1,x).dif;
			cout<<lst<<endl;
		}
	}
}
```
