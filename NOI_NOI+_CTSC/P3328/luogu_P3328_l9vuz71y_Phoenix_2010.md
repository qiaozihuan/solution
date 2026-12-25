暴力出奇迹。

下令 $x=A_{i-1}+1,y=A_{i+1}-1$。

考虑在线段树上直接维护：
$$
\begin{bmatrix}
f_xf_y&f_xf_{y-1}+f_{x-1}f_y&f_{x-1}f_{y-1}&f_x+f_y&f_{x-1}+f_{y-1}&1
\end{bmatrix}
$$

考虑一次加操作带来的贡献，对于 $[l+1,r-1]$，它会使 $f_xf_y$ 变成 $f_{x+1}f_{y+1}$。

$$
\begin{aligned}
&f_{x+1}f_{y+1}\\
=&(f_x+af_{x-1}+b)(f_y+af_{y-1}+b)\\
=&f_xf_y+a(f_xf_{y-1}+f_{x-1}f_y)+a^2f_{x-1}f_{y-1}+b(f_x+f_y)+ab(f_{x-1}+f_{y-1})+b^2
\end{aligned}
$$

同理，我们也可以算出其他项如何改变，因此我们有转移矩阵：

$$
\begin{bmatrix}
1&2&1&0&0&0\\
a&a&0&0&0&0\\
a^2&0&0&0&0&0\\
b&b&0&1&1&0\\
ab&0&0&a&0&0\\
b^2&0&0&2b&0&1
\end{bmatrix}
$$

减操作是加操作的逆运算，不难算出这个矩阵的逆矩阵：

$$
\begin{bmatrix}
0&0&\frac{1}{a^2}&0&0&0\\
0&\frac{1}{a}&-\frac{1}{a^2}&0&0&0\\
1&-\frac{2}{a}&\frac{1}{a^2}&0&0&0\\
0&0&-\frac{b}{a^2}&0&\frac{1}{a}&0\\
0&-\frac{b}{a}&\frac{b}{a^2}&1&-\frac{1}{a}&0\\
0&0&\frac{b^2}{a^2}&0&-\frac{2b}{a}&1
\end{bmatrix}
$$

那么我们先用矩阵快速幂把 $f$ 算出来，然后放到线段树上区间乘区间求和即可。由于任意时刻 $A_i\ge 3$，所以是不用考虑边界情况的。

对于 $l,l-1,r,r+1$，修改时会有一边受到影响。我们再用一个树状数组维护一下 $A$ 的值，这四个点直接暴力改一下即可。

但是如果 $a=0$，那么逆矩阵是不存在的。不过我们可以单独算这种情况的转移矩阵：
$$
\begin{aligned}
&f_{x+1}f_{y+1}\\
=&(f_x+b)(f_y+b)\\
=&f_xf_y+b(f_x+f_y)+b^2
\end{aligned}
$$
$$
\begin{aligned}
&f_{x-1}f_{y-1}\\
=&(f_x-b)(f_y-b)\\
=&f_xf_y-b(f_x+f_y)+b^2
\end{aligned}
$$

此时只需要维护 $f_xf_y,f_x+f_y,1$ 三项即可，有转移矩阵：
$$
\begin{bmatrix}
1&0&0&0&0&0\\
0&0&0&0&0&0\\
0&0&0&0&0&0\\
\pm b&0&0&1&0&0\\
0&0&0&0&0&0\\
b^2&0&0&\pm 2b&0&1
\end{bmatrix}
$$

本题卡时间和空间。首先把线段树上换成矩阵成向量，即答案只保留第一行，而且矩阵不要开 long long，每次乘法强制转换一下。经过测试，时间瓶颈在矩阵快速幂算 $f$。我们可以预处理出矩阵 $2^i$ 次方的答案，这样就不用每次都算了，减少了 $\frac{1}{2}$ 倍常数。而且在下传懒标记时可以先判断一下是否是单位矩阵，如果是就不用管了，这样也可以通过减少乘法次数减小常数。

::::success[代码]
```cpp
#include<bits/stdc++.h>
#define mid (l+r>>1)
using namespace std;
typedef long long ll;
const int N=3e5+5,mod=1e9+7;
struct node1{ll a[3][3];}dw,m1,pw[N];
inline node1 operator * (node1 x,node1 y)
{
	node1 ans;memset(ans.a,0,sizeof(ans.a));
	for(int i=0;i<3;i++) for(int j=0;j<3;j++) for(int k=0;k<3;k++)
	{
		(ans.a[i][j]+=x.a[i][k]*y.a[k][j])%=mod;
	}
	return ans;
}
struct node2{int a[6][6];}dw2;
struct node3{ll a[6];};
inline bool operator != (node2 x,node2 y)
{
	for(int i=0;i<6;i++) for(int j=0;j<6;j++) if(x.a[i][j]!=y.a[i][j]) return true;
	return false;
}
inline node2 operator * (node2 x,node2 y)
{
	if(!(x!=dw2)) return y;
	if(!(y!=dw2)) return x;
	node2 ans;memset(ans.a,0,sizeof(ans.a));
	for(int i=0;i<6;i++) for(int j=0;j<6;j++) for(int k=0;k<6;k++)
	{
		ans.a[i][j]=(ans.a[i][j]+1ll*x.a[i][k]*y.a[k][j])%mod;
	}
	return ans;
}
inline node3 operator + (node3 x,node3 y)
{
	node3 ans;memset(ans.a,0,sizeof(ans.a));
	for(int i=0;i<6;i++) ans.a[i]=(x.a[i]+y.a[i])%mod;
	return ans;
}
inline node3 operator * (node3 x,node2 y)
{
	if(!(y!=dw2)) return x;
	node3 ans;memset(ans.a,0,sizeof(ans.a));
	for(int j=0;j<6;j++) for(int k=0;k<6;k++) (ans.a[j]+=x.a[k]*y.a[k][j])%=mod;
	return ans;
}
struct{node3 val;node2 tag;}t[4*N];
int n,q,tt[N];ll x,y,a[N],ix;
inline int qpow0(int a,int b)
{
	if(!b) return 1;
	ll ans=qpow0(a,b>>1);
	return ans*ans%mod*(b&1?a:1)%mod;
}
inline node1 qpow1(node1 a,int b)
{
	node1 ans=dw;int cnt=0;
	while(b)
	{
		if(b&1) ans=ans*pw[cnt];
		cnt++,b>>=1;
	}
	return ans;
}
inline void md(int i,int x){for(;i<=n;i+=i&-i) tt[i]+=x;}
inline int qa(int i){int ans=0;for(;i;i-=i&-i) ans+=tt[i];return ans;}
inline void col(int p,node2 x){t[p].val=t[p].val*x,t[p].tag=t[p].tag*x;}
inline void pushdown(int p){if(t[p].tag!=dw2) col(p<<1,t[p].tag),col(p<<1|1,t[p].tag),t[p].tag=dw2;}
inline void pushup(int p){t[p].val=t[p<<1].val+t[p<<1|1].val;}
inline void build(int p,int l,int r,int qi,node3 x)
{
	if(l==r){t[p]={x,dw2};t[p].tag=dw2;return;}
	pushdown(p);
	if(qi<=mid) build(p<<1,l,mid,qi,x);
	else build(p<<1|1,mid+1,r,qi,x);
	pushup(p);
}
inline void modify(int p,int l,int r,int ql,int qr,node2 x)
{
	if(ql>qr) return;
	if(l==ql&&r==qr){col(p,x);return;}
	pushdown(p);
	if(qr<=mid) modify(p<<1,l,mid,ql,qr,x);
	else if(ql>mid) modify(p<<1|1,mid+1,r,ql,qr,x);
	else modify(p<<1,l,mid,ql,mid,x),modify(p<<1|1,mid+1,r,mid+1,qr,x);
	pushup(p);
}
inline node3 query(int p,int l,int r,int ql,int qr)
{
	if(l==ql&&r==qr) return t[p].val;
	pushdown(p);
	if(qr<=mid) return query(p<<1,l,mid,ql,qr);
	else if(ql>mid) return query(p<<1|1,mid+1,r,ql,qr);
	else return (query(p<<1,l,mid,ql,mid)+query(p<<1|1,mid+1,r,mid+1,qr));
}
inline void get(int i)
{
	if(i<=1||i>=n) return;
	if(x)
	{
		node1 fx;fx.a[0][0]=1,fx.a[0][1]=(1-y+mod)*ix%mod,fx.a[0][2]=1;
		fx=fx*qpow1(m1,qa(i-1));
		node1 fy;fy.a[0][0]=1,fy.a[0][1]=(1-y+mod)*ix%mod,fy.a[0][2]=1;
		fy=fy*qpow1(m1,qa(i+1)-2);
		node3 tmp;memset(tmp.a,0,sizeof(tmp.a));
		tmp.a[0]=fx.a[0][0]*fy.a[0][0]%mod;
		tmp.a[1]=(fx.a[0][0]*fy.a[0][1]+fx.a[0][1]*fy.a[0][0])%mod;
		tmp.a[2]=fx.a[0][1]*fy.a[0][1]%mod;
		tmp.a[3]=(fx.a[0][0]+fy.a[0][0])%mod;
		tmp.a[4]=(fx.a[0][1]+fy.a[0][1])%mod;
		tmp.a[5]=1;
		build(1,1,n,i,tmp);
	}
	else
	{
		node1 fx;fx.a[0][0]=2,fx.a[0][1]=1,fx.a[0][2]=1;
		fx=fx*qpow1(m1,qa(i-1));
		node1 fy;fy.a[0][0]=2,fy.a[0][1]=1,fy.a[0][2]=1;
		fy=fy*qpow1(m1,qa(i+1)-2);
		node3 tmp;memset(tmp.a,0,sizeof(tmp.a));
		tmp.a[0]=fx.a[0][1]*fy.a[0][1]%mod;
		tmp.a[3]=(fx.a[0][1]+fy.a[0][1])%mod;
		tmp.a[5]=1;
		build(1,1,n,i,tmp);
	}
}
int main()
{
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	dw.a[0][0]=dw.a[1][1]=dw.a[2][2]=1;
	dw2.a[0][0]=dw2.a[1][1]=dw2.a[2][2]=dw2.a[3][3]=dw2.a[4][4]=dw2.a[5][5]=1;
	for(int i=1;i<4*N;i++) t[i].tag=dw2;
	cin>>n>>q>>x>>y;
	ix=qpow0(x,mod-2);
	m1.a[0][0]=m1.a[0][1]=m1.a[2][2]=1;
	m1.a[1][0]=x,m1.a[2][0]=y;
	pw[0]=m1;for(int i=1;i<=30;i++) pw[i]=pw[i-1]*pw[i-1];
	for(int i=1;i<=n;i++) cin>>a[i],md(i,a[i]-a[i-1]);
	for(int i=1;i<=n;i++) get(i);
	node2 t1,t2;memset(t1.a,0,sizeof(t1)),memset(t2.a,0,sizeof(t2));
	if(x)
	{
		t1.a[0][0]=1,t1.a[0][1]=2,t1.a[0][2]=1;
		t1.a[1][0]=t1.a[1][1]=x;
		t1.a[2][0]=x*x%mod;
		t1.a[3][0]=t1.a[3][1]=y,t1.a[3][3]=t1.a[3][4]=1;
		t1.a[4][0]=x*y%mod,t1.a[4][3]=x;
		t1.a[5][0]=y*y%mod,t1.a[5][3]=2*y%mod,t1.a[5][5]=1;
		t2.a[0][2]=ix*ix%mod;
		t2.a[1][1]=ix,t2.a[1][2]=mod-ix*ix%mod;
		t2.a[2][0]=1,t2.a[2][1]=mod-2*ix%mod,t2.a[2][2]=ix*ix%mod;
		t2.a[3][2]=mod-y*ix%mod*ix%mod,t2.a[3][4]=ix;
		t2.a[4][1]=mod-y*ix%mod,t2.a[4][2]=y*ix%mod*ix%mod,t2.a[4][3]=1,t2.a[4][4]=mod-ix;
		t2.a[5][2]=y*y%mod*ix%mod*ix%mod,t2.a[5][4]=mod-2*y%mod*ix%mod,t2.a[5][5]=1;
	}
	else
	{
		t1.a[0][0]=1;
		t1.a[3][0]=y,t1.a[3][3]=1;
		t1.a[5][0]=y*y%mod,t1.a[5][3]=2*y%mod,t1.a[5][5]=1;
		t2.a[0][0]=1;
		t2.a[3][0]=mod-y,t2.a[3][3]=1;
		t2.a[5][0]=y*y%mod,t2.a[5][3]=mod-2*y%mod,t2.a[5][5]=1;
	}
	while(q--)
	{
		string op;int l,r;cin>>op>>l>>r;
		if(op=="plus")
		{
			md(l,1),md(r+1,-1);
			modify(1,1,n,l+1,r-1,t1);
			if(l==r) get(l-1),get(r+1);
			else get(l),get(l-1),get(r),get(r+1);
		}
		else if(op=="minus")
		{
			md(l,-1),md(r+1,1);
			modify(1,1,n,l+1,r-1,t2);
			if(l==r) get(l-1),get(r+1);
			else get(l),get(l-1),get(r),get(r+1);
		}
		else cout<<(l+1<=r-1?query(1,1,n,l+1,r-1).a[0]:0)<<"\n";
	}
	return 0;
}
```
::::
