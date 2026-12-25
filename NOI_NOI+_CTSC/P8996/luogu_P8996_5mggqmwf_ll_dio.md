## 题目大意
给定一个 $n$ 的排列，要对这个排列执行若干次操作，每次操作会将这个排列从中间分成两段并进行一次归并排序的合并过程。现给定 $Q$ 次问询，每次问询求出进行一定次操作后某个位置上的数。
## 题目分析
不难发现，归并操作至多执行n次之后，序列将不会再发生改变。（哪怕不知道归并的这个结论，观察部分分一只给了 $n\le1000$ 也可以得出同样的结论。因此我们可以把询问离线下来，操作一次就记录一次答案。接下来只需要解决如何快速的求归并排序后某个位置上的数即可。
### 找性质
多手算几组样例，不难发现，每一次都会是连续的一段数被移动过去，且这段数中的第一个值是这一段的最大值。因此我们大胆假设，一次洗牌操作是将一个序列分成两段之后，按每段内的前缀最大值排序。

这个结论也很好证明。![我滴证明完成了！](https://cdn.luogu.com.cn/upload/image_hosting/sjdh85bc.png)
如上图，我们令分成两段的序列此时的段首分别为 $a_{i}$，$a_{j}$。因为前缀最大值时单调不降的，所以我们可以证明，在两段内，$a_{i}$ 处的前缀最大值和 $a_{j}$ 处的前缀最大值分别是两段内最小的前缀最大值。当 $a_{j}$ 移动时，$a_{j}<a_{i}$ 一定成立，此时 $a_{j}$ 处的前缀最大值一定最小，而 $a_{j}$ 所在段内所有跟 $a_{j}$ 处前缀最大值相同的 $a_{k}$，它们一定时连续的且一定有 $a_{k}<a_{j}<a_{i}$，所以与 $a_{j}$ 前缀最大值相同的一段一定会被作为一个整体移动，因此假设成立。
### 维护前缀最大值
因此我们需要维护整个序列的前缀最大值，接下来分析前缀最大值在什么情况下会发生改变。

洗牌操作中，后面的合并过程是按照前缀最大值排序，不会改变前缀最大值，但将一个序列分成两半的操作会改变前缀最大值，且只会改变跨越 $\frac{n}{2}+1$ 的一段。这次改变会将这一段分成两段并重新计算后一段的前缀最大值。因此我们可以建立数组 $nxt_{i}$ 来记录 $i$ 后面第一个比 $a_{i}$ 大的位置（即 $i$ 后第一个前缀最大值发生改变的位置），用来方便更改居中段的后半段。

查询操作只需要找第 $k$ 个数所在段即可。这里使用权值线段树来维护以上操作（~~点名批评一个不会平衡树且倍增树状数组天天写挂的铸币~~）。

## 代码

```cpp
#include<bits/stdc++.h>
#define N 200001
#define M 1000001
using namespace std;
typedef long long ll;
ll n,nQ,a[N],ans[M],stk[N],top,nxt[N],rk[N],len[N];
struct Node{
	ll id,pos;
};//结构体用了两遍，一遍是记录离线问询，一遍是记录kth的返回信息。 
vector<Node> q[N];
struct Segment{
	ll l,r,sum;
} tr[4*N];
void brush(ll u){
	if(tr[u].l==tr[u].r) return;
	tr[u].sum=tr[2*u].sum+tr[2*u+1].sum;
}
void build(ll u,ll l,ll r){
	tr[u].l=l; tr[u].r=r; tr[u].sum=0;
	if(l==r) return;
	ll mid=(l+r)/2;
	build(2*u,l,mid); build(2*u+1,mid+1,r);
}
void upd(ll u,ll x,ll val){
	if(tr[u].l==tr[u].r){
		tr[u].sum=val;
		return;
	}
	if(x<=tr[2*u].r) upd(2*u,x,val);
	else upd(2*u+1,x,val);
	brush(u);
}
Node kth(ll u,ll k){
	if(tr[u].l==tr[u].r) return (Node){tr[u].l,k};
	if(k<=tr[2*u].sum) return kth(2*u,k);
	return kth(2*u+1,k-tr[2*u].sum);
}//这里返回两个值，一个是所在段的前缀最大值，一个是这个数在所在段的第几个位置 
void input(){
	scanf("%lld %lld",&n,&nQ);
	for(ll i=1;i<=n;i++) scanf("%lld",&a[i]);
	for(ll i=1;i<=nQ;i++){
		ll cnt,pos;
		scanf("%lld %lld",&cnt,&pos);
		q[min(cnt,n)].push_back((Node){i,pos}); //离线 
	}
}
void solve(){
	stk[++top]=n+1;
	for(ll i=n;i>=1;i--){
		while(top>1&&a[i]>=a[stk[top]]) top--;
		nxt[i]=stk[top]; stk[++top]=i; rk[a[i]]=i;
	}//单调栈求nxt 
	build(1,1,n);
	for(ll i=1;i<=n;i=nxt[i]) upd(1,a[i],nxt[i]-i),len[i]=nxt[i]-i;
	//初始化权值线段树 
//	for(ll i=1;i<=n;i++) printf("%lld ",nxt[i]);
//	printf("\n");
	for(ll iC=0;iC<=n;iC++){
		for(ll i=0;i<q[iC].size();i++){
			Node k=kth(1,q[iC][i].pos);
			ans[q[iC][i].id]=a[rk[k.id]+k.pos-1];
		}//算答案 
		Node k=kth(1,n/2+1);
		if(k.pos==1) continue;//中间段没有跨越两个部分就不用修改 
		upd(1,k.id,k.pos-1);
		for(ll i=rk[k.id]+k.pos-1;i<=rk[k.id]+len[rk[k.id]]-1;i=nxt[i]){//跳他丫的 
			len[i]=min(rk[k.id]+len[rk[k.id]],nxt[i])-i;
			upd(1,a[i],len[i]);
		}
		len[rk[k.id]]=k.pos-1;//这俩顺序不能倒，倒了后半段的前缀最大值更新不了。 
	}
	for(ll i=1;i<=nQ;i++) printf("%lld\n",ans[i]);
}
int main(){
// 	freopen("game.in","r",stdin);
// 	freopen("game.out","w",stdout);
// 上面这段是模拟赛搬原题时写的输入输出 
	input();
	solve();
	return 0;
}
```
