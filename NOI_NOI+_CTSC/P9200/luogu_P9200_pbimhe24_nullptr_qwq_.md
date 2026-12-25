主动弱化限制条件。直接上手做不了一点。

考虑确定下来 $n+1$ 插入到哪里怎么做，显然有 $n$ 种选择（插入到 $i=1,2,\cdots,n$ 的后面）

记录此时的长度为 $n+1$ 的数列 $e_i$ 的前缀和为 $pre_i$。

对于一个起点 $i$，移动到 $j$ 的电荷量，考虑断环成链，将数列 $e_i$ 复制一份到后面，如果有 $i\le j$，那么有到达 $j$ 的电荷量为 $pre_j-pre_{i-1}$，意义是求出区间和。否则，对于 $i>j$ 的情况，有到达 $j$ 的电荷量为 $pre_{j+n+1}-pre_{i-1}$，也就是环上的区间和。

注意到 $\sum e_i=0$，即 $pre_{n+1}$ 恒等于 $0$，显然有 $pre_{j+n+1}=pre_{j}$，那么到达 $j$ 的电荷量就等于 $pre_{j}-pre_{i-1}$，与 $i\leq j$ 没有任何区别，因此可以不考虑位置关系。

考虑记 $f(x,i)=\sum_{j=1}^{n+1}|pre_j-pre_{i-1}|\times c_j$。$x$ 是枚举 $n+1$ 的插入的位置是 $(x,x+1)$ 之间（对于 $x=n$ 是 $(n,1)$ 之间），$i$ 是枚举粒子环游的起点，有 $1\leq x\leq n,1\leq i\leq n+1$。$x$ 是我们最开始就在枚举的东西，考虑从 $i$ 入手做。

因为 $pre_{n+1}=pre_0=0$，所以，对全体的 $i\in [0,n]$ 扫一遍取 $\min$ 就等价于对 $i\in[1,n+1]$ 扫一遍。式子可以改写为 $f(x,i)=\sum_{j=1}^{n+1}|pre_j-pre_i|\times c_i$。

考虑 $i$ 取在什么时可以取到 $\min$。这显然是一个带权中位数的形式。就是考虑，有一个 $\sum c_i$ 个数的序列，对于每个 $j$，在这个序列中有 $c_j$ 个 $pre_j$。对这个排序之后，中位数的值就是我们想要的 $i$。证明的话，调整法或者交换法随便证下就好了。

注意到这个形式不要求对 $(pre_i,c_i)$ 具体的下标做出要求，考虑以 $pre_i$ 为值域的下标进行维护。

注意到 $\sum c_i$ 是定值，那么找出来的中位数 $x$ 就是满足，下标 $\leq x$（也就是所有 $pre_j\leq x$ 的 $j$），对于 $c_i$ 前缀和第一个 $\ge \lceil \dfrac{\sum_{i=1}^{n+1} c_i}{2}\rceil$ 的 $x$。因为前缀和会变，考虑用权值线段树维护，下标为 $pre_{i}$，存的值为 $c_i$，直接在线段树二分就可以处理。

现在考虑移动 $n+1$ 插入的位置。
考虑操作的序列，现在 $n+1$ 在整个序列第 $i$ 个，移动到第 $i-1$ 个。

注意到每次只会影响前一个位置的前缀和值，直接模拟即可。具体的，考虑初始状态是放在 $n$ 之后，也就是 
$\lbrace1,2,\cdots,n,n+1\rbrace$，然后把 $n+1$ 逐个往前移动。

每次移动形如将： 

$\lbrace1,2,\cdots,i-2,i-1,n+1,i,i+1,\cdots,n\rbrace$

更改为：

$\lbrace1,2,\cdots,i-2,n+1,i-1,i,i+1,\cdots,n\rbrace$

直接对这两个位置进行修改即可。

因为直接在数据结构上二分，所以时间复杂度 $O(n\log n)$。都放双 $\log$ 过去了，为什么不开大空间到 $512\text{ MB}$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ll long long
#define pb push_back
#define fi first
#define se second
#define inf 1e9
#define pii pair<int,int>
#define F(i,a,b) for(int i=a;i<=(b);i++)
#define dF(i,a,b) for(int i=a;i>=(b);i--)
#define wh(lzm) while(lzm--)
#define lowbit(x) (x&(-x))
#define HH printf("\n")
#define eb emplace_back
using namespace std;
int read(){
	int x=0,f=1;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-') f=-1;c=getchar();}
	while(c>='0'&&c<='9') x=(x<<3)+(x<<1)+(c^48),c=getchar();
	return x*f;
}
const int maxn=500005;
int n,a[maxn],b[maxn];
ll pre[maxn],ans=1e18;
const int D=2.5e9;
void chkmin(ll &x,ll y){ x=min(x,y); }
void chkmax(ll &x,ll y){ x=max(x,y); }
namespace seg{
	ll t[maxn<<5],sz[maxn<<5];
	signed ls[maxn<<5],rs[maxn<<5],cnt,R=0;
	void update(signed &o,int l,int r,int pos,int val){
		if(!o) o=++cnt;
		sz[o]+=val,t[o]+=1ll*pos*val;
		if(l==r) return;
		int mid=(l+r)>>1;
		(pos<=mid)?update(ls[o],l,mid,pos,val):update(rs[o],mid+1,r,pos,val);
	}
	int query(signed o,int l,int r,int ql,int qr){
		if(!o) return 0;
		if(ql<=l&&qr>=r)return sz[o];
		int mid=(l+r)>>1,rt=0;
		if(ql<=mid) rt=query(ls[o],l,mid,ql,qr);
		if(qr>mid) rt+=query(rs[o],mid+1,r,ql,qr);
		return rt;
	}
	int Query(signed o,int l,int r,int ql,int qr){
		if(!o) return 0;
		if(ql<=l&&qr>=r)return t[o];
		int mid=(l+r)>>1,rt=0;
		if(ql<=mid) rt=Query(ls[o],l,mid,ql,qr);
		if(qr>mid) rt+=Query(rs[o],mid+1,r,ql,qr);
		return rt;
	}
	int find(signed o,int l,int r,int k){
		if(!o) return 0;
		if(l==r) return l;
		int mid=(l+r)>>1;
		return (sz[ls[o]]>=k)?find(ls[o],l,mid,k):find(rs[o],mid+1,r,k-sz[ls[o]]);
	}
}
using namespace seg;
signed main(){
	n=read();
	int sum=0;
	F(i,1,n+1) a[i]=read(),sum+=a[i];
	sum=(sum+1)>>1;
	F(i,1,n) b[i]=read(),pre[i]=pre[i-1]+b[i];
	b[n+1]=-pre[n];
	F(i,1,n+1) update(R,-D,D,pre[i],a[i]);
	dF(i,n+1,1){
		int pos=find(R,-D,D,sum);
		int lcnt=query(R,-D,D,-D,pos-1),rcnt=query(R,-D,D,pos+1,D);
		int lsum=Query(R,-D,D,-D,pos-1),rsum=Query(R,-D,D,pos+1,D);
		chkmin(ans,rsum-lsum-rcnt*pos+lcnt*pos);
		if(i==1) break;
		update(R,-D,D,pre[i],a[i-1]-a[n+1]);
		update(R,-D,D,pre[i-1],-a[i-1]);
		pre[i-1]+=b[n+1]-b[i-1];
		update(R,-D,D,pre[i-1],a[n+1]);
	}
	cout<<ans;
}
```
