一道水紫。

注意到我们把任何一个表达式中的加号换成减号，减号换成加号后，后面的几项都能抵消掉，只留下第一项的两倍。

形式化地，$\forall f(a_{[1,n]})=a_1 \times a_2 \times \cdots a_k+g(a_{[k+1,n]}) \ (k < n)$，我们总能找到另一个表达式 $h(a_{[1,n]})=a_1 \times a_2 \times \cdots a_k+g(a_{[k+1,n]})$，使得 $f+h=2 \times \prod _{i=1}^k a_i$。对与 $k=n$ 的情况，由于只有一个多项式，单独处理即可。

根据组合数学，前 $k-1$ 个符号为乘号，第 $k$ 个不为乘号，后面随便选的表达式种数为 $2 \times 3^{n-k-1} \ (k < n)$，则以点 $i$ 为乘法结尾点的贡献为：

- $2 \times 3^{n-k-1} \times \prod _{i=1}^k a_i \ (k < n)$
- $\prod _{i=1}^n a_i \ (k = n)$

于是，我们不难得出，不修改时，所有表达式的和为 $\sum _ {i=1} ^ {n-1} (2 \times 3 ^{n-k-1} \times \prod _{i=1}^k a_i) + \prod _{i=1}^n a_i$。

那如果要修改怎么办呢？注意到改变 $a_t$ 的值，只会影响到 $t$ 以后的 $\sum _ {i=t} ^ {n-1} (2 \times 3 ^{n-k-1} \times \prod _{i=1}^k a_i) + \prod _{i=1}^n a_i$。令原来的 $t$ 后面的总和为 $S$，则当 $a_t$ 被修改为 $x$ 时，$S$ 恰好被乘上 $\frac{x}{a_t}$。

我们可以考虑用前缀积数组存储 $pre_i=\prod _{i=1}^n$， 将以每个点为乘法结尾点的贡献存到线段树中，这个线段树要支持三种操作：

1. 将区间 $[l,r]$ 中所有数都乘上 $x$。
2. 将区间 $[l,r]$ 中所有数都除以 $x$。
3. 求区间 $[l,r]$ 中所有数之和。

因为答案需要模上 $10^9+7$，所以第二种操作相当于是乘上 $x$ 的逆元，实际上就是第一种操作。

因此，我们维护一个区间和与一个乘法标记即可。

但是，数据中会有 $a_i=0$ 或 $x=0$ 的情况，怎么办？

我们每次将 $x$ 重新赋值给 $a_i$。
- 当 $a_i=0$ 时，$i$ 后面的数贡献显然为 $0$。我们维护一个满足 $a_i=0$ 的 $i$ 的集合，设集合中最小值为 $r$，答案即为只要求区间 $[1,r-1]$ 中贡献和。
- 当 $a_i \ne 0$时，我们找到下标为 $i$ 的上一次非 $0$ 数 $y$，并将区间 $[1,r-1]$ 中贡献乘上 $\frac{x}{y}$，答案亦为只要求区间 $[1,r-1]$ 中贡献和。

对于前缀积数组 $pre$，我们也要做些小调整。

当 $a_i=0$ 时，我们不直接乘，而是让 $pre_i=pre_{i-1}$。这样做，可以更快的进行修改操作，防止后面的贡献都为 $0$，且显然是正确的，因为当 $a_i=0$ 时，不用查询 $i$ 后面的数的贡献。

说了那么多，现在上代码！

My code:
```cpp
#include<bits/stdc++.h>
#define int long long
#define fi first
#define se second
#define lowbit(x) (x&(-x))
#define mkp make_pair
#define push_back emplace_back
#define max(a,b) ((a)>(b)?(a):(b))
#define min(a,b) ((a)<(b)?(a):(b))
#define I_love_wxq_forever
using namespace std;
const int N=2e5+5,p=1e9+7;
typedef pair<int,int> pii;
int n,q,a[N],zero[N],pre[N],pw[N],val[4*N],tag[4*N],la[N],cnt;
set<int> st;
inline int inv(int a){
	int n=p-2,ans=1;
	while(n){
		if(n&1) ans=ans*a%p;
		n>>=1;
		a=a*a%p;
	}
	return ans%p;
}
void pushdown(int rt){
	if(tag[rt]){
		val[rt<<1]=val[rt<<1]*tag[rt]%p;
		val[rt<<1|1]=val[rt<<1|1]*tag[rt]%p;
		tag[rt<<1]=tag[rt<<1]*tag[rt]%p;
		tag[rt<<1|1]=tag[rt<<1|1]*tag[rt]%p;
		tag[rt]=1;
	}
}
void build(int rt,int l,int r){
    if(l>r) return ;
	tag[rt]=1;
	if(l==r){
		if(l!=n) val[rt]=pre[l]*2*pw[n-l-1]%p;
		else val[rt]=pre[l];
		return ;
	}
	int mid=(l+r)>>1;
	if(l<=mid) build(rt<<1,l,mid);
	if(r>mid) build(rt<<1|1,mid+1,r);
	val[rt]=(val[rt<<1]+val[rt<<1|1])%p;
}
void mul(int rt,int l,int r,int ql,int qr,int k){
    if(l>r) return ;
	if(ql<=l&&r<=qr){
		val[rt]=val[rt]*k%p;
		tag[rt]=tag[rt]*k%p;
		return ;
	}
	pushdown(rt);
	int mid=(l+r)>>1;
	if(ql<=mid) mul(rt<<1,l,mid,ql,qr,k);
	if(qr>mid) mul(rt<<1|1,mid+1,r,ql,qr,k);
	val[rt]=(val[rt<<1]+val[rt<<1|1])%p;
}
void div(int rt,int l,int r,int ql,int qr,int k){
    if(l>r) return ;
	if(ql<=l&&r<=qr){
		val[rt]=val[rt]*inv(k)%p;
		tag[rt]=tag[rt]*inv(k)%p;
		return ;
	}
	pushdown(rt);
	int mid=(l+r)>>1;
	if(ql<=mid) div(rt<<1,l,mid,ql,qr,k);
	if(qr>mid) div(rt<<1|1,mid+1,r,ql,qr,k);
	val[rt]=(val[rt<<1]+val[rt<<1|1])%p;
}
int ask(int rt,int l,int r,int ql,int qr){
    if(l>r) return 0;
	if(ql<=l&&r<=qr) return val[rt];
	pushdown(rt);
	int mid=(l+r)>>1,ans=0;
	if(ql<=mid) ans=(ans+ask(rt<<1,l,mid,ql,qr))%p;
	if(qr>mid) ans=(ans+ask(rt<<1|1,mid+1,r,ql,qr))%p;
	return ans%p;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>q;
	pre[0]=1;
	for(int i=1;i<=n;i++){
        cin>>a[i];
        if(a[i]==0) st.insert(i),pre[i]=pre[i-1];
        else pre[i]=(pre[i-1]*a[i])%p;
    }
	pw[0]=1;
	for(int i=1;i<=n;i++) pw[i]=pw[i-1]*3%p;
	build(1,1,n);
	while(q--){
		int pos,x;
		cin>>pos>>x;
		if(x==0){
            st.insert(pos);
            if(a[pos]) la[pos]=a[pos];
        }
		else{
            if(a[pos]==0){
                st.erase(pos);
                if(la[pos]) div(1,1,n,pos,n,la[pos]);
                mul(1,1,n,pos,n,x);
            }else{
                div(1,1,n,pos,n,a[pos]);
                mul(1,1,n,pos,n,x);
            }
		}
		a[pos]=x;
        if(!st.size()) cout<<ask(1,1,n,1,n)<<'\n';
        else cout<<ask(1,1,n,1,(*st.begin())-1)<<'\n';
	}
	return 0;
}
```
