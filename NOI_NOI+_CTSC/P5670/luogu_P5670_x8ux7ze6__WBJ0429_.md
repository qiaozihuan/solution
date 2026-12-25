好厉害的题！

题意简化：区间加，区间求异或和。

因为有 `l r` 这类的操作，所以我们要用线段树维护下标。区间加好做，用懒标记维护即可。那么这题唯一的难点，就是如何有加懒标的情况下，维护区间异或和。

异或跟什么有关？

首先应该会想到拆位，这是处理位运算比较常见的方式。把所有的数都拆成二进制形式，那么每一位只有 $0$ 和 $1$。对于每一位，通过维护区间 $1$ 数量的奇偶性，来判断答案的这一位是什么。

这种方法是不行的。如果这样能做，那么肯定是从低位到高位依次枚举的，这是为了处理进位。但并不是每个数都要进位，且有后效性，那么就必须讨论一个个不同的数了。所以查询操作的时间复杂度一定是线性以上的。

其次通过观察值域 $V=2^m-1<2^{10}$，则可以想到在线段树维护下标后的每一段维护值域。

- 区间加好刻画，它就是将所有的数都向左移 $x$ 位。（假设值域连续且单减）如果有的数溢出了值域范围，则将它对 $2^m$ 取模。这个值域是可以用 `bool` 数组类型来存的，因为相同的数值异或起来为 $0$。
- 而区间异或和就是将所有的这一段段做异或操作，最后再暴力 $O(V)$ 扫一遍即可。

但是区间加的左移操作仍然是 $O(V)$ 的。既然每一位都是 `bool` 类型，那么就可以用 `bitset` 了。然后 `bitset` 的左移操作时间复杂度为 $O(\frac{V}{\omega})$，勉强能够通过。

不过还有一点需要注意，`bitset` 的大小是固定的。所以要么就用点黑科技 `tr2::dynamic_bitset`，要么就浪费一点，都开 $1024$ 位。

::::success[Code]
```
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
int n,m,q,a[N],mx,MX;
struct Segment_Tree{
	int lazy_add;
	bitset<1024>bs;
}tr[N<<2];
bitset<1024>ans;
inline int ls(int rt){
	return rt<<1;
}
inline int rs(int rt){
	return rt<<1|1;
}
inline void push_up(int rt){
	tr[rt].bs=tr[ls(rt)].bs^tr[rs(rt)].bs;
}
inline void push_down(int rt){
	if(!tr[rt].lazy_add)return;
	tr[ls(rt)].lazy_add+=tr[rt].lazy_add;
	tr[ls(rt)].lazy_add%=MX;
	tr[ls(rt)].bs=(tr[ls(rt)].bs<<tr[rt].lazy_add)|(tr[ls(rt)].bs>>(1024-tr[rt].lazy_add));
	tr[rs(rt)].lazy_add+=tr[rt].lazy_add;
	tr[rs(rt)].lazy_add%=MX;
	tr[rs(rt)].bs=(tr[rs(rt)].bs<<tr[rt].lazy_add)|(tr[rs(rt)].bs>>(1024-tr[rt].lazy_add));
	tr[rt].lazy_add=0;
}
inline void build(int rt,int l,int r){
	if(l==r){
		tr[rt].bs[a[l]]=1;
		return;
	}
	int mid=(l+r)>>1;
	build(ls(rt),l,mid);
	build(rs(rt),mid+1,r);
	push_up(rt);
}
inline void add_range(int rt,int l,int r,int L,int R,int val){
	if(L<=l&&r<=R){
		tr[rt].lazy_add+=val;
		tr[rt].lazy_add%=MX;
		tr[rt].bs=(tr[rt].bs<<val)|(tr[rt].bs>>(1024-val));
		return;
	}
	push_down(rt);
	int mid=(l+r)>>1;
	if(mid>=L)add_range(ls(rt),l,mid,L,R,val);
	if(mid+1<=R)add_range(rs(rt),mid+1,r,L,R,val);
	push_up(rt);
}
inline void ask_range(int rt,int l,int r,int L,int R){
	if(L<=l&&r<=R){
		ans^=tr[rt].bs;
		return;
	}
	push_down(rt);
	int mid=(l+r)>>1;
	if(mid>=L)ask_range(ls(rt),l,mid,L,R);
	if(mid+1<=R)ask_range(rs(rt),mid+1,r,L,R);
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m>>q;
	mx=(1<<m)-1;
	MX=mx+1;
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	build(1,1,n); 
	while(q--){
		int op,l,r,x;
		cin>>op>>l>>r;
		if(op==1){
			cin>>x;
			add_range(1,1,n,l,r,x);
		}
		else{
			ans=0;
			ask_range(1,1,n,l,r);
			int res=0;
			for(int i=0;i<1024;i++){
				if(ans[i]){
					res^=i;
				}
			}
			cout<<(res&mx)<<'\n';
		}
	}
} 
```
::::
