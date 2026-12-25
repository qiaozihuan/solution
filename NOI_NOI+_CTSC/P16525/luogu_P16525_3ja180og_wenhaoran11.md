## 题解
看到区间变成相同的值，可以直接差分，考虑这三个操作分别是什么，我们先考虑区间变零。

设差分数组为 $c$，一操作就为 $c_l-1$，$c_{r+1}+1$，二操作为 $c_k-1$，三操作就为 $c_1-1$，$c_{k+1}+1$。

因为二三操作没有代价，所以  $c_i > 0$ 的部分不会产生任何代价，所以只有小于零的部分需要加法进行操作，然后三操作相当于你有 $c_1$ 次免费的加一机会，所以代价是固定的，就是。

$$
\max(\sum_{i=1}^{n} \max(0,-c_i) - c_1,0)
$$

这个式子表示是负数的 $c_i$ 需要通过一操作花费一的代价，但是有 $c_1$ 次不需要消耗。

接下来考虑 $p \ne 0$ 的情况，其实就相当于所有 $a_i - p$，然后 $c_1 - p$，其它不变，式子依据题意还要减去 $p$，那么对于确定的数组 $a$，记 $a$ 的最小值为 $t$，那么 $p$ 的上界就是 $t$，他的贡献就是如下式子。

$$
\min_{p=1}^{t} (\max(\sum_{i=1}^{n} \max(0,a_i - a_{i-1})) - (a_1 - p) - p,0)
$$

紧接着我们观察到 $p$ 的上升并不对 $\max(\sum_{i=2}^{n} \max(0,a_i - a_{i-1})$，因为是差分数组喵，但是 $a_1 - p$ 是有可能会减一的，除非是负数，然后后面的两个 $p$ 实际上是抵消了的，所以 $p$ 变大一定不劣，我们直接将 $p = t$。

式子变成。

$$
\max(\sum_{i=1}^{n} \max(0,a_i - a_{i-1})) - (a_1 - t) - t,0)
$$

也就是。

$$
(\sum_{i=1}^{n} \max(0,a_i - a_{i-1})) - a_1
$$

接下来我们先处理最后面的 $-a_1$，也就是对于其它来说都是随便选，式子为。

$$
\sum_{i=0}^{v_i} -i \prod_{j=i+1}^{n} (v_j+1)
$$

等于。

$$
-\frac{v_1(v_1+1)}{2} \prod_{j=i+1}^{n} (v_j+1)
$$

接下来我们来处理这个差分式子，我们只考虑有贡献的部分，我们设 $k$ 表示 $a_{i-1}$ 的取值，那么 $k \le \min(v_i,v_{i-1})$，不然一定没有贡献，这个时候 $a_i$ 可以取 $k+1$ 到 $v_i$，造成 $1$ 到 $v_i - k$ 的贡献，等差数列求一下就是。

$$
ans_i = \sum_{k=0}^{\min(v_i,v_{i-1})} \frac{(v_i-k+1)(v_i-k)}{2}
$$

最后还要考虑一下别的值的贡献，就是。

$$
ans_i = ans_i \times \prod_{j=1,j \neq i,j \neq i-1}^{n} (v_j+1)
$$

然后我们继续优化，注意这里的 $ans_i$ 是没有乘上最后后的一堆连乘的 $ans_i$，设 $g_i = \frac{ans_i}{(v_i+1)(v_{i-1}+1)}$，那么答案就为。

$$
\prod_{i=1}^{n} (v_i+1)\sum_{j=2}^{n} g_j - \frac{v_1(v_1+1)}{2} \prod_{j=i+1}^{n} (v_j+1)
$$

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e5+5,mod=1e9+7;
int n,q,inv2,inv6,v[N];
int qpow(int a,int b){
	int res=1;
	while(b){
		if(b&1) res=res*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return res;
}
int f(int x,int y){
	int ans;
	if(y>=x){
		ans=x*(x+1)%mod*(x+2)%mod*inv6%mod;
	}else{
		int d=x-y;
		int cnt=(d-1)*d%mod*(d+1)%mod*inv6%mod;
		ans=(x*(x+1)%mod*(x+2)%mod*inv6%mod-cnt+mod)%mod;
	}
	return ans*qpow(x+1,mod-2)%mod*qpow(y+1,mod-2)%mod;
}
struct node1{
	int x,lazy;
}; 
node1 tree1[4*N];
void pushup1(int p){
	tree1[p].x=tree1[p<<1].x*tree1[p<<1|1].x%mod;
}
void pushdown1(int p,int l,int r){
	if(tree1[p].lazy!=-1){
		int mid=(l+r)>>1;
		tree1[p<<1].x=qpow(tree1[p].lazy+1,mid-l+1);
		tree1[p<<1].lazy=tree1[p].lazy;
		tree1[p<<1|1].x=qpow(tree1[p].lazy+1,r-mid);
		tree1[p<<1|1].lazy=tree1[p].lazy;
		tree1[p].lazy=-1;
	}
}
void build1(int p,int l,int r){
	tree1[p].lazy=-1;
	if(l==r){
		tree1[p].x=v[l]+1;
		return;
	}
	int mid=(l+r)>>1;
	build1(p<<1,l,mid);
	build1(p<<1|1,mid+1,r);
	pushup1(p);
}
void update1(int p,int l,int r,int L,int R,int x){
	if(L<=l&&r<=R){
		tree1[p].x=qpow(x+1,r-l+1);
		tree1[p].lazy=x;
		return;
	}
	if(tree1[p].lazy!=-1) pushdown1(p,l,r);
	int mid=(l+r)>>1;
	if(L<=mid) update1(p<<1,l,mid,L,R,x);
	if(mid<R) update1(p<<1|1,mid+1,r,L,R,x);
	pushup1(p);
}
int query1(int p,int l,int r,int L,int R){
	if(L<=l&&r<=R){
		return tree1[p].x;
	}
	if(tree1[p].lazy!=-1) pushdown1(p,l,r);
	int res=1,mid=(l+r)>>1;
	if(L<=mid) res=res*query1(p<<1,l,mid,L,R)%mod;
	if(mid<R) res=res*query1(p<<1|1,mid+1,r,L,R)%mod;
	return res;
}
int query_v(int p,int l,int r,int pos){
	if(l==r){
		return tree1[p].x-1;
	}
	if(tree1[p].lazy!=-1) pushdown1(p,l,r);
	int mid=(l+r)>>1;
	if(pos<=mid) return query_v(p<<1,l,mid,pos);
	else return query_v(p<<1|1,mid+1,r,pos);
}
struct node2{
	int sum,lazy;
};
node2 tree2[4*N];
void pushup2(int p){
	tree2[p].sum=(tree2[p<<1].sum+tree2[p<<1|1].sum)%mod;
}
void pushdown2(int p,int l,int r){
	if(tree2[p].lazy!=-1){
		int mid=(l+r)>>1;
		tree2[p<<1].sum=(mid-l+1)*tree2[p].lazy%mod;
		tree2[p<<1].lazy=tree2[p].lazy;
		tree2[p<<1|1].sum=(r-mid)*tree2[p].lazy%mod;
		tree2[p<<1|1].lazy=tree2[p].lazy;
		tree2[p].lazy=-1;
	}
}
void build2(int p,int l,int r){
	tree2[p].lazy=-1;
	if(l==r){
		tree2[p].sum=f(v[l-1],v[l])%mod;
		return;
	}
	int mid=(l+r)>>1;
	build2(p<<1,l,mid);
	build2(p<<1|1,mid+1,r);
	pushup2(p);
}
void update2(int p,int l,int r,int L,int R,int x){
	if(L<=l&&r<=R){
		tree2[p].sum=(r-l+1)*x%mod;
		tree2[p].lazy=x;
		return;
	}
	if(tree2[p].lazy!=-1) pushdown2(p,l,r);
	int mid=(l+r)>>1;
	if(L<=mid) update2(p<<1,l,mid,L,R,x);
	if(mid<R) update2(p<<1|1,mid+1,r,L,R,x);
	pushup2(p);
}
int query2(int p,int l,int r,int L,int R){
	if(L<=l&&r<=R){
		return tree2[p].sum;
	}
	if(tree2[p].lazy!=-1) pushdown2(p,l,r);
	int mid=(l+r)>>1,res=0;
	if(L<=mid) res=(res+query2(p<<1,l,mid,L,R))%mod;
	if(mid<R) res=(res+query2(p<<1|1,mid+1,r,L,R))%mod;
	return res;
}
signed main(){
	inv2=qpow(2,mod-2);
	inv6=qpow(6,mod-2);
	scanf("%lld%lld",&n,&q);
	for(int i=1;i<=n;i++){
		scanf("%lld",&v[i]);
	}
	build1(1,1,n);
	build2(1,1,n);
	while(q--){
		int op,l,r,x;
		scanf("%lld%lld%lld",&op,&l,&r);
		if(op==1){
			scanf("%lld",&x);
			int pre=(l>=2)?query_v(1,1,n,l-1):0;
			int nxt=(r+1<=n)?query_v(1,1,n,r+1):0;
			update1(1,1,n,l,r,x);
			if(l+1<=r) update2(1,1,n,l+1,r,f(x,x));
			if(l>=2) update2(1,1,n,l,l,f(pre,x));
			if(r+1<=n) update2(1,1,n,r+1,r+1,f(x,nxt));
		}else{
			int vl=query_v(1,1,n,l);
			int p1=query1(1,1,n,l,r);
			int p2=(l+1<=r)?query1(1,1,n,l+1,r):1;
			int s=(l+1<=r)?query2(1,1,n,l+1,r):0;
			int cnt=vl*(vl+1)%mod*inv2%mod*p2%mod;
			int ans=(p1*s%mod-cnt+mod)%mod;
			printf("%lld\n",ans); 
		}
	} 
	return ~(-1);
}
```
