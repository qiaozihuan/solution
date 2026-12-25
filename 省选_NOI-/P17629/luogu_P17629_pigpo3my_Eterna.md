![](https://cdn.luogu.com.cn/upload/image_hosting/non6gv9d.png)

这张图怎么这么大。。。

记 $w=32$ 为字长。

### $T=1$

可能有人直接发现了答案就是 $\max\{a_i,a_i \operatorname{xor} s\}$ 之与，其实这个是正确的。

考虑 $s$ 的最高位，我们只要一直控制 $a_i$ 使得它在这一位上是 $1$ 一定最优。

也就是说，设这一位为 $h$。$a_i$ 的第 $h$ 位为 $1$ 就不异或 $s$，否则异或 $s$。

对每个 $h$ 维护一棵线段树即可。时间复杂度为 $\mathcal{O}(nw+q \log n)$，空间复杂度为 $\mathcal{O}(nw)$。

考虑将空间优化至线性。可以直接按 $w$ 为块长底层分块，时间复杂度退化为 $\mathcal{O}\big((n+q)w\big)$。std 写的是这个。

更普及的方法可以选择对每种 $h$ 单独处理，时间复杂度不变。但是是离线的。

---

### $T=2$

依次考虑 $a_i$，记前面得到的 or 和为 $k$。

考虑此时在 $k$ 上为 $0$，在 $s$ 上为 $1$ 的位置，设这种位置的数量是 $g$。

假如我们不异或可以让这种位置减少 $m$ 个，则我们选择异或可以使这种位置减少 $(g-m)$ 个。

注意到 $\max\{m,g-m\}\ge g/2$。如果我们每次都选择最大的那个只需经过 $\log w$ 个 $a_i$ 就可以使 $s$ 上为 $1$ 的位置在答案上均为 $1$。此时答案达到了上界。

所以讨论区间长度，当区间长度 $\ge \log w$ 时，直接输出区间或或上 $s$ 即可。

当区间长度 $< \log w$ 是，直接暴力枚举所有选法，只有 $\mathcal{O}(w)$ 种情况。

时间复杂度为 $\mathcal{O}\big(n+q w \log w\big)$ 或 $\mathcal{O}\big(n+q w\big)$。

::::info[参考代码]
```cpp
#include<bits/stdc++.h>
#define int unsigned
#define rd read()
#define gc pa == pb && (pb = (pa = buf) + fread(buf, 1, 100000, stdin), pa == pb) ? EOF : *pa++
using namespace std;
static char buf[100000], * pa(buf), * pb(buf);
const int N=500005,w=32,S=-1;
inline int read(){
	register int x=0,s=gc;while(!isdigit(s))s=gc;
	while(isdigit(s))x=(x<<1)+(x<<3)+(s^48),s=gc;
	return x;
}
unsigned long long out;
int n,q,s,res,a[N];
struct seg1{
	int p,A[N>>3];
	inline int O(int l,int r){
		int res=S;
		for(int i=l;i<=r;++i)res&=(((a[i]>>p&1)||p==w)?a[i]:(S^a[i]));
		return res;
	}
	inline void B(int id,int l,int r){
		if(r-l<w)return A[id]=O(l,r),void();int mid=l+r>>1;
		B(id<<1,l,mid),B(id<<1|1,mid+1,r),A[id]=(A[id<<1]&A[id<<1|1]);
	}
	inline int Q(int id,int l,int r,int x,int y){
		if(x<=l&&y>=r)return A[id];if(r-l<w)return O(max(l,x),min(r,y));int mid=l+r>>1,res=S;
		if(x<=mid)res=Q(id<<1,l,mid,x,y);if(y>mid)res&=Q(id<<1|1,mid+1,r,x,y);return res;
	}
}t[w+1];
struct seg2{
	int A[N<<2];
	inline void B(int id,int l,int r){
		if(l==r)return A[id]=a[l],void();int mid=l+r>>1;
		B(id<<1,l,mid),B(id<<1|1,mid+1,r),A[id]=(A[id<<1]|A[id<<1|1]);
	}
	inline int Q(int id,int l,int r,int x,int y){
		if(x<=l&&y>=r)return A[id];int mid=l+r>>1,res=0;
		if(x<=mid)res=Q(id<<1,l,mid,x,y);if(y>mid)res|=Q(id<<1|1,mid+1,r,x,y);return res;
	}
}T;
inline void dfs(int l,int r,int x){
	if(l>r)return res=max(res,x),void();
	dfs(l+1,r,x|(s^a[l])),dfs(l+1,r,x|a[l]);
}
inline void sol1(){
	for(int i=0;i<=w;++i)t[i].p=i,t[i].B(1,1,n);
	for(int i=1,l,r,h,d,D;i<=q;++i)
		l=rd,r=rd,s=rd,h=w-__builtin_clz(s)-1,
		out+=1ull*i*((t[h].Q(1,1,n,l,r)&s)|
		(t[w].Q(1,1,n,l,r)&(s^S)));
}
inline void sol2(){
	T.B(1,1,n);
	for(int i=1,l,r;i<=q;++i){
		l=rd,r=rd,s=rd;
		if(r-l>4)out+=1ll*i*(T.Q(1,1,n,l,r)|s);
		else res=0,dfs(l,r,0),out+=1ull*i*res;
	}
}
signed main(){
	int OP=rd;n=rd,q=rd;for(int i=1;i<=n;++i)a[i]=rd;
	if(OP==1)sol1();if(OP==2)sol2();
	cout<<out<<'\n';return 0;
}
```
::::
