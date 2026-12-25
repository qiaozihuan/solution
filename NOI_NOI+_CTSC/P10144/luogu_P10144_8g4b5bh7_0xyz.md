场上做法。

不难发现如果 $(u,v)$ 是好的，那么 $(u,v-1)$ 也是好的。所以我们只要对于每个 $u$ 求出一个最大的 $v$ 即可，可以对 $u,v$ 双指针。

打表可以发现合法的 L 的取值范围是一段开区间，对于所有相邻的值 $a$ 和 $b$，只有 $(-\infty,a),(a,\frac{a+b}{2}),(\frac{a+b}{2},b),(b,\infty)$ 有本质区别。为了方便维护，直接将它们乘 2，以整数的方式维护。

我们在双指针的同时要快速查询每个区间合不合法，我这里用的是线段树。对于线段树上的每个点 $x$，维护一个 $2\times 2$ 的矩阵。$x_{i,j}$ 代表了区间左端点 $l$ 折还是不折，$j$ 代表右端点 $r$ 折还是不折。

主要的问题是区间合并，拿出相邻的两个元素 $a,b$。

无论 $a,b$ 关系如何，一定可以只折其中一个：

$$\begin{cases}2L-a<b\to 2L\in ls_{i,1}\land(-inf,a+b)\land rs_{0,j}&\text{a 折 b 不折}\\a<2L-b\to2L\in ls_{i,0}\land(a+b,inf)\land rs_{1,j}&\text{a 不折 b 折}\end{cases}$$

然后对于都折或者都不折的情况：

$$\begin{cases}\text{a<b 恒成立}\to 2L \in ls_{i,0}\land rs_{0,j} &a<b\\2L\in \emptyset&a=b\\\text{2L-a<2L-b 恒成立}\to 2L\in ls_{i,1}\land rs_{1,j}&a>b\end{cases}$$

所以 $x_{i,j}$ 就是上面所有情况的并。那么我们建树之后直接查询区间的 $x_{i,j}$ 的四个区间里是不是有一个不为空就可以了。虽然没有修改，但是由于空间原因不用 ST 表。

时间复杂度 $O(n\log n)$，空间复杂度 $O(n)$。

提示：不开 O2 只有 64 分，但是 WC 自动开 O2。

```cpp
#include<bits/stdc++.h>
#define F first
#define S second
using namespace std;
typedef long long ll;
typedef pair<ll,ll> P;
const ll z=1e18,inf=1e13,_=2e6+5;
ll n,a[_],ans;
struct N{P w[2][2];}s[_];
P O(P x,P y){
	if(x.F==z)return y;
	if(y.F==z)return x;
	return {min(x.F,y.F),max(x.S,y.S)};
}
P A(P x,P y){
	if(x.F==z||y.F==z||max(x.F,y.F)>=min(x.S,y.S))return {z,z};
	return {max(x.F,y.F),min(x.S,y.S)};
}
N mer(N x,N y,ll u,ll v){
	N p;
	for(ll i=0;i<2;i++)
		for(ll j=0;j<2;j++){
			p.w[i][j]=O(A(A(x.w[i][1],{-inf,u+v}),y.w[0][j]),A(A(x.w[i][0],{u+v,inf}),y.w[1][j]));
			if(u<v)p.w[i][j]=O(p.w[i][j],A(x.w[i][0],y.w[0][j]));
			if(u>v)p.w[i][j]=O(p.w[i][j],A(x.w[i][1],y.w[1][j]));
		}
	return p;
}
void build(ll x,ll l,ll r){
	if(l==r){
		s[x].w[0][0]=s[x].w[1][1]={-inf,inf};
		s[x].w[0][1]=s[x].w[1][0]={z,z};
		return;
	}
	ll d=(l+r)>>1;
	build(x<<1,l,d);build(x<<1|1,d+1,r);
	s[x]=mer(s[x<<1],s[x<<1|1],a[d],a[d+1]);
}
N query(ll x,ll l,ll r,ll ql,ll qr){
	if(ql<=l&&r<=qr)return s[x];
	ll d=(l+r)>>1;
	if(ql<=d&&d<qr)return mer(query(x<<1,l,d,ql,qr),query(x<<1|1,d+1,r,ql,qr),a[d],a[d+1]);
	if(ql<=d)return query(x<<1,l,d,ql,qr);
	else return query(x<<1|1,d+1,r,ql,qr);
}
bool ask(ll l,ll r){
	N p=query(1,1,n,l,r);
	return p.w[0][0].F<p.w[0][0].S||p.w[0][1].F<p.w[0][1].S||p.w[1][0].F<p.w[1][0].S||p.w[1][1].F<p.w[1][1].S;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	for(ll i=1;i<=n;i++)cin>>a[i];
	build(1,1,n);
	for(ll i=1,j=1;i<=n;i++){
		while(j<n&&ask(i,j+1))j++;
		ans+=j-i;
	}
	cout<<ans<<'\n';
	return 0;
}
```
