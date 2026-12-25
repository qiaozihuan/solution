# 思路

首先对题目做一个中译中，最直白的就是 $\displaystyle\sum_{i=l}^r\max(0,\min(\max_{j=l}^{i-1}H_j,\max_{j=i+1}^rH_j)-H_i)$。太长了，设 $M=\displaystyle\max_{i=l}^rH_i$，$p_i=\displaystyle\max_{j=l}^iH_j$，$q_i=\displaystyle\max_{j=i}^rH_j$，然后化一下式子：$\sum_{i=l}^r\max(0,\min(p_{i-1},q_{i+1})-H_i)=\sum_{i=l}^r\min(p_i,q_i)-H_i=\sum_{i=l}^r(p_i+q_i-M-H_i)$。

考虑怎么求这个东西。$M$ 是好办的了，$\sum H_i$ 也不难，问题是 $\sum p_i$ 和 $\sum q_i$。可以考虑[单侧递归线段树](https://www.luogu.com.cn/problem/P4198)，复杂度是 $O(n\log n+q\log^2n)$，值得注意的是不能认为 $n,q$ 同阶。
# 实现

首先单侧递归的函数应该会写（拷一下楼房重建），参考代码：

```cpp
// 查询区间内的前缀最大值与 lim 取 max 后的和
int qsp(int p,int l,int r,int lim){
	if(mx[p]<=lim)  return lim*(r-l+1); // 区间内所有数都小于 lim
	if(l==r)  return sp[p]; // 到了叶子，直接返回
	pushdn(p,l,r);
	if(mx[ls]<=lim)  return (mid-l+1)*lim+qsp(rs,mid+1,r,lim); // 左孩子被 lim 直接覆盖掉了，考虑右孩子
	else  return qsp(ls,l,mid,lim)+sp[p]-sp[ls]; // 左孩子没被完全覆盖掉，右孩子的贡献与 lim 无关
}
```

简要说一下单侧递归线段树的区间查询。我们找到所有需要的区间（只会有 $O(\log n)$ 个），然后每个区间的 $\sum p_i$ 利用它前面所有区间的前缀最大值单侧递归进行查询。

至于其他部分，区间修改打懒标记是简单的，`pushup` 借助 `qsp` 和 `qsq` 实现不难。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int rd(){// {{{
	int r=0;bool w=0;char ch=getchar();
	while(ch<'0'||ch>'9')  w=ch=='-'?1:0,ch=getchar();
	while(ch>='0'&&ch<='9')  r=r*10+(ch^48),ch=getchar();
	return w?-r:r;
}// }}}
const int N=5e6+5;
int n,q,a[N];
int mx[N<<2],sm[N<<2],sp[N<<2],sq[N<<2],tg[N<<2];
#define ls (p<<1)
#define rs (p<<1|1)
#define mid ((l+r)>>1)
inline void chg(int p,int l,int r,int v){
	tg[p]+=v,mx[p]+=v,sm[p]+=(r-l+1)*v;
	sp[p]+=(r-l+1)*v,sq[p]+=(r-l+1)*v;
}
inline void pushdn(int p,int l,int r){
	if(!tg[p])  return;
	chg(ls,l,mid,tg[p]);
	chg(rs,mid+1,r,tg[p]);
	tg[p]=0;
}
int qsp(int p,int l,int r,int lim){
	if(mx[p]<=lim)  return lim*(r-l+1);
	if(l==r)  return sp[p];
	pushdn(p,l,r);
	if(mx[ls]<=lim)  return (mid-l+1)*lim+qsp(rs,mid+1,r,lim);
	else  return qsp(ls,l,mid,lim)+sp[p]-sp[ls];
}
int qsq(int p,int l,int r,int lim){
	if(mx[p]<=lim)  return lim*(r-l+1);
	if(l==r)  return sq[p];
	pushdn(p,l,r);
	if(mx[rs]<=lim)  return (r-mid)*lim+qsq(ls,l,mid,lim);
	else  return qsq(rs,mid+1,r,lim)+sq[p]-sq[rs];
}
void pushup(int p,int l,int r){
	mx[p]=max(mx[ls],mx[rs]);
	sm[p]=sm[ls]+sm[rs];
	sp[p]=sp[ls]+qsp(rs,mid+1,r,mx[ls]);
	sq[p]=sq[rs]+qsq(ls,l,mid,mx[rs]);
}
void build(int p,int l,int r){
	if(l==r){
		mx[p]=sm[p]=sp[p]=sq[p]=a[l];
		return;
	}
	build(ls,l,mid),build(rs,mid+1,r);
	pushup(p,l,r);
}
struct interval{int p,l,r;};
vector<interval> all;
void qall(int p,int l,int r,int x,int y){
	if(x<=l&&r<=y)  return all.push_back({p,l,r});
	pushdn(p,l,r);
	if(x<=mid)  qall(ls,l,mid,x,y);
	if(y>mid)  qall(rs,mid+1,r,x,y);
}
int query(int l,int r){
	all.clear();
	qall(1,1,n,l,r);
	int smm=0,mxx=-1e18,spp=0,sqq=0;
	for(auto[p,l,r]:all)  smm+=sm[p],mxx=max(mxx,mx[p]);
	for(int i=0,cur=-1e18;i<all.size();i++){
		spp+=qsp(all[i].p,all[i].l,all[i].r,cur);
		cur=max(cur,mx[all[i].p]);
	}
	for(int i=all.size()-1,cur=-1e18;~i;i--){
		sqq+=qsq(all[i].p,all[i].l,all[i].r,cur);
		cur=max(cur,mx[all[i].p]);
	}
	return spp+sqq-smm-mxx*(r-l+1);
}
void upd(int p,int l,int r,int x,int y,int v){
	if(x<=l&&r<=y)  return chg(p,l,r,v);
	pushdn(p,l,r);
	if(x<=mid)  upd(ls,l,mid,x,y,v);
	if(y>mid)  upd(rs,mid+1,r,x,y,v);
	pushup(p,l,r);
}
signed main(){
	n=rd(),q=rd();
	for(int i=1;i<=n;i++)  a[i]=rd();
	build(1,1,n);
	while(q--){
		int op=rd(),l=rd()+1,r=rd()+1;
		if(op==0)  upd(1,1,n,l,r,rd());
		else  printf("%lld\n",query(l,r));
	}
	return 0;
}
```
:::
