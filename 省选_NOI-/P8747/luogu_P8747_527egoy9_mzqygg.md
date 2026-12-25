题意很简单易懂，有两种操作：将前缀降序排序和将后缀升序排序。

因为原序列就是升序的，我们显然可以得到一个结论：最终的答案一定由两部分组成，一段降序的序列加上一段升序的序列。

不妨令上升部分的第一个数的位置为断点。

我们先考虑这个断点是如何变化的，假设当前断点所处于的下标为 $x$。

若当前的操作 $p=0$，如果 $q<x$ 那么当前的操作不会对序列产生任何影响。

同理若当前的操作 $p=1$，如果 $q\ge x$ 那么当前的操作不会对序列产生任何影响。

反之断点则会产生变化。

具体地，在 $p=0$ 的时候 $x$ 会变为 $q+1$，在 $p=1$ 的时候则会变为 $q$。

这步做完之后，我们需要改变所有有效操作之后每个点的升降序变化。

令降序的点状态为 0，升序的点状态为 1。

我们通过上面的分析已经可以计算出每个操作的有效长度了，即 $x-q+1$ 或者 $q-x$，分别对应 $p=0$ 和 $p=1$ 两种操作，赋值对应长度的目标单点状态即可。

最后求值的时候，我们只需要查询每个点的升降序状态再进行整合输出即可。

容易想到使用线段树来维护上面的操作，只需要支持区间赋值和最终的单点查询即可，线段树的部分在代码中有完整的解释。

自此，这道题就解决了。

::::success[code]
```cpp
#include <bits/stdc++.h>
#define ls u<<1
#define rs u<<1|1
using namespace std;
const int N=1e5+10; 
int n,m,op,x,pos=1,cnt0,cnt1,ans[N][2];
//令降序为0，升序为1 
struct node{
	int l,r,len,s,tag;//len为区间长度，s为区间内1的个数，故len-s为区间内0的个数 
}tr[N<<2];
void pushup(int u){
	tr[u].s=tr[ls].s+tr[rs].s;
}
void pushdown(int u){
	//这里的下传是=，而不是+= 
	if(tr[u].tag!=-1){
		tr[ls].tag=tr[rs].tag=tr[u].tag;
		tr[ls].s=tr[ls].len*tr[u].tag;
		tr[rs].s=tr[rs].len*tr[u].tag;
		tr[u].tag=-1;
	}
}
void build(int u,int l,int r){
	//因为tag除了为1之外也有可能需要为0，所以初值必须设为非0的数，此处设为了-1 
	tr[u]={l,r,r-l+1,0,-1};
	if(l==r){
		tr[u].s=1;//初始状态一定是升序 
		return ;
	}
	int mid=l+r>>1;
	build(ls,l,mid);
	build(rs,mid+1,r);
	pushup(u);
}
void upd0(int u,int v){//区间1变0 
	if(tr[u].s<=v){//区间内的1可以全部被变成0 
		tr[u].s=0;
		tr[u].tag=0;
		return ;
	}
	pushdown(u);
	int rem=tr[ls].s;//剩下的1 
	if(rem>=v)upd0(ls,v);//左子树1够了，可以直接往左走 
	else{//左子树不够 
		upd0(ls,rem);//先把左子树走了 
		upd0(rs,v-rem);//再去右子树把剩下的v-rem给走了 
	}
	pushup(u);
}
void upd1(int u,int v){//区间0变1，同理，唯一不同的就是区间内求1的个数的方式变成了len-s 
	if(tr[u].len-tr[u].s<=v){
		tr[u].s=tr[u].len;
		tr[u].tag=1;
		return ;
	}
	pushdown(u);
	int rem=tr[ls].len-tr[ls].s;
	if(rem>=v)upd1(ls,v);
	else{
		upd1(ls,rem);
		upd1(rs,v-rem);
	}
	pushup(u);
}
int ask(int u,int l,int r,int p){//最基础的单点查询 
	if(l==r)return tr[u].s;
	pushdown(u);
	int mid=l+r>>1;
	if(p<=mid)return ask(ls,l,mid,p);
	else return ask(rs,mid+1,r,p);
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	build(1,1,n);
	while(m--){
		cin>>op>>x;
		if(op==0){
			if(x>=pos){
				upd0(1,x-pos+1);
				pos=x+1;
			}
		}else{
			if(x<pos){
				upd1(1,pos-x);
				pos=x;
			}
		}
	}
	for(int i=1;i<=n;i++){
		if(ask(1,1,n,i))ans[++cnt1][1]=i;
		else ans[++cnt0][0]=i;
	}
	for(int i=cnt0;i>=1;i--)cout<<ans[i][0]<<' ';
	for(int i=1;i<=cnt1;i++)cout<<ans[i][1]<<' ';
	return 0;
}
```
