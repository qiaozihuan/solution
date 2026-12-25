（如果你需要一个简单的做法，请跳过这篇题解。）

记 $a_i=0/1$ 为每个位置的状态，$0$ 代表不会被预先排序，$1$ 代表会被预先排序，初始状态下 $a_i=i\bmod 2$。

假设 $L_{d,i}=\sum_{j=1}^{i}[a_j=d],R_{d,i}=\sum_{j=i}^n[a_j=d],k=\sum_{i=1}^na_i$。

计算逆序对数量的期望是简单的：分成 $00$ 和 $01(10)$ 两类，第一类贡献显然为 $\frac{1}{2}$，计算第二类（$a_i=1,a_j=0$）的贡献考虑在 $1,2,3,\cdots ,m$ 中的一个位置插入一个数代表 $a_j$ 的排名，得到答案为 $\frac{L_i}{k+1}$。

将这个东西拆成形如 $a_i=1,a_j=1,a_k=0(i\le j<k\vee i\ge j>k)$ 的三元组，每个三元组贡献为 $\frac{1}{k+1}$，线段树维护即可获得 $50$ 分。

现在考虑算方差，它是每种情况下逆序对数量的平方的平均数减去期望的平方，后半部分是简单的。

前半部分的计算考虑对于每个 $((x,y),(z,w))(x<y,z<w)$ 求 $p_x>p_y\wedge p_z>p_w$ 的概率。

计算概率时，可以不考虑 $a_i=0$ 且 $i\ne x,y,z,w$ 的数，只考虑剩下的数的排名。

$x=z,y=w$ 是简单的。

$x,y,z,w$ 互不相等时，将其分为如下几类：

如果 $a_x=a_y=0$ 或 $a_z=a_w=0$，则二者互为独立事件，直接将概率相乘即可。实际计算时需要预处理选出一个 $a_x=a_y=0$ 的排列的方案数。

否则，肯定有 $a_x+a_y=a_z+a_w=1$。

考虑枚举 $a=1$ 的位置，分类讨论 $a_x=1,a_y=1$ 和 $a_z=1,a_w=1$，则所有概率之和分别为：

$$\frac{2}{(k+1)(k+2)}\sum_{i=1}^n\sum_{j=i+1}^n[a_i=a_j=1]L_{0,i}(L_{0,j}-1)(k-i+2)(k-j+1)
\\
\frac{2}{(k+1)(k+2)}\sum_{i=1}^n\sum_{j=i+1}^n[a_i=a_j=1](R_{0,i}-1)R_{0,j}\cdot i(j+1)
\\
\frac{2}{(k+1)(k+2)}\sum_{i=1}^n\sum_{j=i+1}^n[a_i=a_j=1]
i(k-j+1)(R_{0,i}L_{0,j}-(L_{0,j}-L_{0,i}))
\\
\frac{2}{(k+1)(k+2)}\sum_{i=1}^n\sum_{j=i+1}^n[a_i=a_j=1]L_{0,i}R_{0,j}(j(k-j+1)+(j+1)(j-i))
$$

从大到小枚举 $i$ 动态维护含 $j$ 的部分的和即可。

第三种情况是 $x,y,z,w$ 中恰有三个不同的值，此时考虑出现两次的值 $u$。

如果 $a_u=1$，则其余两个位置必定为 $0$，容易计算。

如果 $a_x=a_y=a_z=a_w=0$，则概率和位置无关，也容易计算。

否则如果 $u=x=z,a_x=0$，那么 $a_y+a_w=1$，在公共的位置计算贡献，相当于在右边选出一个 $0$ 一个 $1$，然后两个 $0$ 的值不能都比 $1$ 位置的值小，可以直接计算，需要维护 $\binom n2$ 的前缀和。

如果 $a_x=a_y=a_z=0,u=y=z,a_w=1$，那么在 $1$ 的位置计算贡献，需要在前面选出两个 $0$ 并且大小递减，这个是简单的。

如果 $a_x=a_z=1,u=y=w,a_y=0$，那么在 $x$ 的位置计算贡献，需要在右边选出一个 $1$ 一个 $0$ 且 $0$ 位置的值比 $x$ 位置的值更小。

以上所有情况都可以做到 $O(n)$，不存在其它本质不同的情况。总时间复杂度 $O(n)$。

需要使用 `__int128` 防止中间结果溢出。~~如果你知道代码里每一块对应的是哪一种情况的话~~，具体实现可以参考代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define lll __int128
#define lson (u<<1)
#define rson (u<<1|1)
const ll N=400007;
ostream& operator <<(ostream& out,__int128 x){
	static int stk[N],top;top=0;
	if (x==0){out<<0;return out;}
	if (x<0){out<<'-';x=-x;}
	while(x){
		stk[++top]=x%10;x/=10;
	}
	while(top) out<<stk[top--];
	return out;
}
__int128 abs(__int128 x){return x>=0?x:-x;}
__int128 gcd(__int128 A,__int128 B){return B?gcd(B,A%B):A;}
struct frac{
	__int128 A,B;
	frac(){A=0;B=1;}
	frac(__int128 a,__int128 b=1){
		A=a;B=b;
	}
	void output(){
		__int128 g=gcd(abs(A),abs(B));
		cout<<(A/=g)<<'/'<<(B/=g);
	}
	void refresh(){
		__int128 g=gcd(abs(A),abs(B));
		A/=g;B/=g;
	}
};
ostream& operator <<(ostream& out,const frac& a){
	__int128 g=gcd(abs(a.A),abs(a.B));
	out<<a.A/g<<'/'<<a.B/g;
	return out;
}
frac operator +(const frac& a,const frac& b){if (a.A==0) return b;if (b.A==0) return a;ll g=gcd(a.B,b.B);return frac(a.A*(b.B/g)+(a.B/g)*b.A,a.B/g*b.B);}
frac operator -(const frac& a,const frac& b){if (a.A==0) return frac(-b.A,b.B);if (b.A==0) return a;ll g=gcd(a.B,b.B);return frac(a.A*(b.B/g)-(a.B/g)*b.A,a.B/g*b.B);}
frac operator *(const frac& a,const frac& b){if (a.A==0||b.A==0) return frac();return frac(a.A*b.A,a.B*b.B);}
frac& operator +=(frac& a,const frac& b){a=a+b;return a;}
ll C2(ll n){return n*(n-1)/2;}
namespace X{
	frac ans1,ans2;
	__int128 pre[N];
	void solve(ll n,ll m){
		ll odd=n+1>>1,even=n>>1;m=odd;
		ans1=frac(C2(even),2);ans1.refresh();
		for (int i=1;i<=n;++i) pre[i]=pre[i-1]+C2(i);
		for (int i=1,p=1,L=0,R=even;i<=n;i+=2){
			ans1+=frac(L*(odd+1-p),odd+1)+frac(R*p,odd+1);
			++L;--R;++p;
		}
		ans1.refresh();
		cout<<ans1<<'\n';
		ans2=ans1+frac((__int128)even*(even-1)/2*(even-2)*(even-3)/4,2);
		ans2.refresh();
		__int128 S=C2(odd+2),K=C2(even-1),A=0;
		frac tmp=0;
		for (int i=1,p=1,L=0,R=even;i<=n;i+=2){
			ans2+=frac(L*(odd+1-p)*K,odd+1)+frac(R*p*K,odd+1);
			ans2.refresh();
			++L;--R;++p;
		}
		for (int i=1,p=1,L=0,R=even;i<=n;i+=2){
			ans2+=frac((__int128)C2(L)*C2(odd+2-p)*3,S);
			ans2+=frac((__int128)C2(R)*C2(p+1)*3,S);
			ans2+=frac((__int128)L*R*p*(odd+1-p),S);
			ans2+=frac(A*(m-p+1)*2,m+1);
			A+=L;
			ans2.refresh();
			++L;--R;++p;
		}
		for (int i=2,p=1,L=1,R=odd-1;i<=n;i+=2){
			ans2+=frac((even-p)*(R*S-pre[odd+1]+pre[p+1]),S);
			ans2+=frac((p-1)*(L*S-pre[odd+1]+pre[odd+1-p]),S);
			ans2+=frac((p-1)*(even-p)+(C2(p-1)+C2(even-p))*2,3);
			++L;--R;++p;
			ans2.refresh();
		}
		__int128 S1=0,S2=0,S3=0,S4=0,S5=0,S6=0;A=0;
		for (ll i=(n+1)/2,L=even-(n%2==0),R=(n%2==0);i;--i,--L,++R){
			ans2+=frac((L*(m-i+2)*S5+(R-1)*i*S2+((R-1)*i*S1+L*i*S3)+(L*S6-L*i*S2)),S);
			S1+=L*(m-i+1);S2+=R*(i+1);S3+=(m-i+1);S4+=R*(m-i+2)*i;S5+=(L-1)*(m-i+1);S6+=R*i*(m+2);
			ans2+=frac(i*A*2,(m+1));
			ans2.refresh();
			A+=R;
		}
		ans2.refresh();
		ans2=ans2-ans1*ans1;
		cout<<ans2<<'\n';
	}
}
struct sgt{
	ll tag[N],c0[N],c1[N];
	__int128 s0[N],s1[N],val[N],len[N];
	void pushup(ll u){
		c0[u]=c0[lson]+c0[rson];c1[u]=c1[lson]+c1[rson];
		s0[u]=s0[lson]+s0[rson]+c1[lson]*c0[rson];
		s1[u]=s1[lson]+s1[rson]+c1[lson]*c1[rson];
		val[u]=val[lson]+val[rson]+c1[lson]*s0[rson]+s1[lson]*c0[rson];
	}
	void cover(ll u,ll v){
		tag[u]=v;val[u]=0;
		if (v==0){
			c0[u]=len[u];c1[u]=s0[u]=s1[u]=0;
		}
		else{
			c0[u]=s0[u]=0;c1[u]=len[u];s1[u]=len[u]*(len[u]+1)/2;
		}
	}
	void pushdown(ll u){
		if (tag[u]!=-1){
			cover(lson,tag[u]);cover(rson,tag[u]);
			tag[u]=-1;
		}
	}
	void build(ll u,ll l,ll r,ll d){
		len[u]=r-l+1;tag[u]=-1;
		if (l==r){
			c0[u]=c1[u]=s0[u]=s1[u]=val[u]=0;
			if ((l&1)==d) c1[u]=s1[u]=1;
			else c0[u]=1;
			return;
		}
		int mid=l+r>>1;
		build(lson,l,mid,d);build(rson,mid+1,r,d);
		pushup(u);
	}
	void cover(ll u,ll l,ll r,ll L,ll R,ll v){
		if (L<=l&&r<=R){cover(u,v);return;}
		int mid=l+r>>1;pushdown(u);
		if (L<=mid) cover(lson,l,mid,L,R,v);
		if (R>mid) cover(rson,mid+1,r,L,R,v);
		pushup(u);
	}
}A,B;
ll n,m;
void output(){
	__int128 X=A.val[1],Y=B.val[1];
	ll cnt=A.c1[1];
	cout<<(frac(X+Y,cnt+1)+frac(C2(n-cnt),2))<<'\n';
}
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>m;
	X::solve(n,m);
	A.build(1,1,n,1);
	B.build(1,1,n,n&1);
	for (int l,r,v,i=1;i<=m;++i){
		cin>>l>>r>>v;
		A.cover(1,1,n,l,r,v);
		B.cover(1,1,n,n-r+1,n-l+1,v);
		output();
	}
	return 0;
}
```
