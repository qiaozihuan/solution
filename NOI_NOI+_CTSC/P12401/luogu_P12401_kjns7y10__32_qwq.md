我们定义 $f_i$ 表示 $i$ 的合法右端点数目，我们考虑将值域从大往小递推，对于一个 $H$，如果把 $h=H$ 的加入后，如果不对称的话，显然 $f_i=0$，否则 $f_i\gets f_{i+1}+1$，如果 $H=h$ 的不对称，那么显然去掉它们之后也是不对称的，$f_{i+1}=0,f_{i}=1$；否则因为加入的是对称的，合法的右端点只会增加一个 $i$，因此有 $f_{i}=f_{i+1}+1$，答案显然是 $\sum f_i$。

我们令 $\ge i$ 的 $h$ 全部加进来为对称的的状态为 $1$，那么 $f_i$ 等价于 $i$ 所在的极长连续 $1$ 段内，$i$ 及 $i$ 右边 $1$ 的数目。那么我们令 $l$ 表示极长连续 $1$ 段的长度，容易发现答案为 $\sum \dfrac{l(l+1)}{2}$。

注意到对于 $(i,n-i+1)(h_i\le h_{n-i+1})$，显然在长度为 $(h_i,h_{n-i+1}]$ 时，只会加入 $n-i+1$，是不合法的。

因为有修改操作，所以我们不便于直接区间推平，考虑维护每个位置被不合法的 $i$ 贡献了几次，这样就转化为了维护极长连续最小值段，然后显然只有最小值为 $0$ 是才有答案。

这样直接拿线段树维护最小、最左、最右、总贡献即可。

```cpp
#include<bits/stdc++.h>
#define endl '\n'
#define int long long
#define ls p<<1
#define rs p<<1|1
using namespace std;
const int N=2e5+5,M=6.6e5+5;
int n,q,h[N],tag[M<<2];
struct ST{
	int l,r,sum,L,R,mi;
	ST operator +(const ST &o) const{
		if(mi<o.mi) return ST({l,o.r,sum,L,0,mi});
		if(mi>o.mi) return ST({l,o.r,o.sum,0,o.R,o.mi});
		return ST({l,o.r,sum+o.sum-R*(R+1)/2-o.L*(o.L+1)/2+(R+o.L)*(R+o.L+1)/2,L==r-l+1?L+o.L:L,o.R==o.r-o.l+1?R+o.R:o.R,mi});
	}
	ST operator +(const int &o) const{ return ST({l,r,sum,L,R,mi+o}); }
}t[M<<2];
void build(int p,int l,int r){
	if(l==r){
		t[p]=ST({l,r,1,1,1,0});
		return;
	}
	int mid=l+r>>1;
	build(ls,l,mid),build(rs,mid+1,r);
	t[p]=t[ls]+t[rs];
}
void update(int p,int ql,int qr,int val){
	if(ql<=t[p].l&&t[p].r<=qr){
		tag[p]+=val;
		t[p]=t[p]+val;
		return;
	}
	if(ql<=t[ls].r) update(ls,ql,qr,val);
	if(t[rs].l<=qr) update(rs,ql,qr,val);
	t[p]=(t[ls]+t[rs])+tag[p];
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;++i) cin>>h[i];
	build(1,1,h[n+1>>1]);
	for(int i=1;i<=(n>>1);++i) if(h[i]!=h[n-i+1]) update(1,min(h[i],h[n-i+1])+1,max(h[i],h[n-i+1]),1);
	if(!t[1].mi) cout<<t[1].sum<<endl;
	else cout<<0<<endl;
	while(q--){
		int i,j;
		cin>>i>>j;
		if(h[i]!=h[n-i+1]) update(1,min(h[i],h[n-i+1])+1,max(h[i],h[n-i+1]),-1);
		h[i]=j;
		if(h[i]!=h[n-i+1]) update(1,min(h[i],h[n-i+1])+1,max(h[i],h[n-i+1]),1);
		if(!t[1].mi) cout<<t[1].sum<<endl;
		else cout<<0<<endl;
	}
	return 0;
}
```
