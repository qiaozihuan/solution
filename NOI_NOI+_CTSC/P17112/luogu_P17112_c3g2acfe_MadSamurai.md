赛时第一眼很容易想到差分 gcd：区间加常数时只会修改两个差分位置。但这题加的是每个位置自己的 $b_i$，一次修改 $[l,r]$ 后，中间的差分会变成

$$
(a_i-a_{i-1})+(b_i-b_{i-1}),
$$

相当于给一整段加上另一段固定但不相等的数，普通的差分线段树并不能继续做。

换一个角度，对每个位置建立二维向量

$$
v_i=(a_i,b_i),
$$

并考虑一个区间内这些向量生成的整数格

$$
L=\left\{\sum_i k_i v_i\mid k_i\in\mathbb Z\right\}.
$$

这个格可以用两个生成元写成下面的形式：

$$
L=\langle(c,g),(h,0)\rangle,\qquad g,h\ge0.
$$

解释一下为什么。所有格点第二维能够取到的数构成一个整数理想，它一定是 $g\mathbb Z$，其中 $g=\gcd(b_i)$。取一个第二维恰好为 $g$ 的格点，记为 $(c,g)$；所有第二维为 $0$ 的格点，其第一维同样构成某个 $h\mathbb Z$。任意格点减去若干个 $(c,g)$ 后第二维都能变成 $0$，所以这两个生成元确实能表示整个格。

原数组 $a_i$ 的所有整数线性组合，正好就是格中所有点的第一维，因此

$$
\gcd(a_l,a_{l+1},\dots,a_r)=\gcd(c,h).
$$

再看修改。一次 $a_i\gets a_i+b_i$ 等价于把区间中的所有向量做同一个剪切变换

$$
(x,y)\longmapsto(x+y,y).
$$

于是两个生成元变成

$$
(c,g)\longmapsto(c+g,g),\qquad(h,0)\longmapsto(h,0).
$$

也就是说，整段修改只需要令 $c\gets c+g$，天然可以打懒标记。现在只剩下如何合并两个区间。

设左右区间分别是

$$
L_1=\langle(c_1,g_1),(h_1,0)\rangle,\qquad
L_2=\langle(c_2,g_2),(h_2,0)\rangle.
$$

先考虑 $g_1,g_2>0$。令 $g=\gcd(g_1,g_2)$，用扩展欧几里得找出 $x,y$ 满足

$$
xg_1+yg_2=g.
$$

那么新格中第二维为 $g$ 的生成元可以取为

$$
x(c_1,g_1)+y(c_2,g_2)=(xc_1+yc_2,g),
$$

所以新的 $c=xc_1+yc_2$。第二维为 $0$ 的部分除了原来的 $h_1,h_2$，还多出

$$
\frac{g_2}{g}(c_1,g_1)-\frac{g_1}{g}(c_2,g_2)
=\left(\frac{g_2}{g}c_1-\frac{g_1}{g}c_2,0\right).
$$

因此合并公式为

$$
h=\gcd\left(h_1,h_2,\frac{g_2}{g}c_1-\frac{g_1}{g}c_2\right).
$$

若其中一个 $g$ 为 $0$，说明那个子格完全在横轴上，只需把它的 $h$ 合并进另一个区间；若两个都是 $0$，则新的 $h=\gcd(h_1,h_2)$。

叶子也很好初始化：$b_i>0$ 时取 $(c,g,h)=(a_i,b_i,0)$；$b_i=0$ 时取 $(0,0,a_i)$。另外，$(c,g)$ 换成 $(c+kh,g)$ 不会改变格，所以每次合并后都可以令 $c\gets c\bmod h$，避免中间值不断膨胀。

做到这里就是一棵普通的懒标记线段树。不过我最开始的版本在 Subtask 5 有两个测试点轻微 TLE。这里 $g$ 始终是若干个 $b_i$ 的 gcd，而 $b_i\le1000$，所以把每一对 $(g_1,g_2)$ 的扩欧结果缓存下来；同时只在 $c$ 真正超出 $[0,h)$ 时取模，并换成 `fread/fwrite`。这几处改动能压掉约三成时间。

单次修改、询问的复杂度为 $O(\log n\log V)$，其中 $\log V$ 来自整数 gcd，通常可以看作 $O(\log n)$；空间复杂度为 $O(n+1000^2)$。

下面给出卡常后的实现：

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
const int N=700005;
struct dat{ll c,h;int g,lz;}t[N<<2];
struct bez{short d,x,y;}bz[1001][1001];
ll gd(ll x,ll y){if(x<0)x=-x;if(y<0)y=-y;while(y){ll z=x%y;x=y;y=z;}return x;}
ll exgcd(ll a,ll b,ll&x,ll&y){
	if(!b){x=1;y=0;return a;}
	ll z=exgcd(b,a%b,y,x);y-=a/b*x;return z;
}
inline bez getbez(int a,int b){
	bez&z=bz[a][b];
	if(!z.d){
		ll x,y,d=exgcd(a,b,x,y);
		z={(short)d,(short)x,(short)y};
		bz[b][a]={(short)d,(short)y,(short)x};
	}
	return z;
}
inline void fix(dat&x){
	if(x.h&&(x.c<0||x.c>=x.h)){
		x.c%=x.h;
		if(x.c<0)x.c+=x.h;
	}
}
inline dat mg(const dat&a,const dat&b){
	dat z={0,0,0,0};
	if(!a.g&&!b.g){z.h=gd(a.h,b.h);return z;}
	if(!a.g){z=b;z.lz=0;z.h=gd(a.h,b.h);fix(z);return z;}
	if(!b.g){z=a;z.lz=0;z.h=gd(a.h,b.h);fix(z);return z;}
	bez e=getbez(a.g,b.g);ll d=e.d;
	z.g=e.d;
	z.c=(ll)e.x*a.c+(ll)e.y*b.c;
	ll w=(b.g/d)*a.c-(a.g/d)*b.c;
	z.h=gd(gd(a.h,b.h),w);
	fix(z);
	return z;
}
vector<ll>a,b;
void build(int p,int l,int r){
	t[p].lz=0;
	if(l==r){
		if(b[l])t[p]={a[l],0,(int)b[l],0};
		else t[p]={0,a[l],0,0};
		return;
	}
	int m=(l+r)>>1;
	build(p<<1,l,m);build(p<<1|1,m+1,r);
	t[p]=mg(t[p<<1],t[p<<1|1]);
}
void put(int p,int v){t[p].c+=(ll)v*t[p].g;t[p].lz+=v;fix(t[p]);}
void down(int p){if(t[p].lz){put(p<<1,t[p].lz);put(p<<1|1,t[p].lz);t[p].lz=0;}}
void add(int p,int l,int r,int x,int y){
	if(x<=l&&r<=y){put(p,1);return;}
	down(p);
	int m=(l+r)>>1;
	if(x<=m)add(p<<1,l,m,x,y);
	if(y>m)add(p<<1|1,m+1,r,x,y);
	t[p]=mg(t[p<<1],t[p<<1|1]);
}
dat ask(int p,int l,int r,int x,int y){
	if(x<=l&&r<=y)return t[p];
	down(p);
	int m=(l+r)>>1;
	if(y<=m)return ask(p<<1,l,m,x,y);
	if(x>m)return ask(p<<1|1,m+1,r,x,y);
	return mg(ask(p<<1,l,m,x,y),ask(p<<1|1,m+1,r,x,y));
}
namespace IO{
	const int S=1<<20;
	char ib[S],ob[S];int ip,il,op;
	inline int gc(){
		if(ip==il){il=fread(ib,1,S,stdin);ip=0;if(!il)return -1;}
		return ib[ip++];
	}
	inline int rd(){
		int c=gc(),x=0;
		while(c<'0'||c>'9')c=gc();
		while(c>='0'&&c<='9'){x=x*10+c-'0';c=gc();}
		return x;
	}
	inline void pc(char c){
		if(op==S)fwrite(ob,1,S,stdout),op=0;
		ob[op++]=c;
	}
	inline void wt(ll x){
		char s[24];int n=0;
		do{s[n++]=x%10+'0';x/=10;}while(x);
		while(n)pc(s[--n]);
		pc('\n');
	}
	void flush(){fwrite(ob,1,op,stdout);op=0;}
}
int main(){
	int T=IO::rd();
	while(T--){
		int n=IO::rd(),q=IO::rd();
		a.resize(n+1);b.resize(n+1);
		for(int i=1;i<=n;i++)a[i]=IO::rd();
		for(int i=1;i<=n;i++)b[i]=IO::rd();
		build(1,1,n);
		while(q--){
			int op=IO::rd(),l=IO::rd(),r=IO::rd();
			if(op==1)add(1,1,n,l,r);
			else{dat z=ask(1,1,n,l,r);IO::wt(gd(z.c,z.h));}
		}
	}
	IO::flush();
	return 0;
}
```
