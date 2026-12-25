# Solution

比较简单小清新的计数题。

一种比较直接的思路是枚举分割奶牛们的横线或者竖线。但是非常容易发现你这样会算重！

算重差不多有两种：一种是奶牛们能被多条同一方向的线分割；另一种奶牛在横竖方向上都能分成两块。

考虑先求出横竖两个方向能被分割的组队的数量的总和；然后减掉两个方向组队都能被分割的队伍的总和。

前者相对容易。不妨设我们处理竖线分割。如果一种方案的奶牛，红蓝队在水平方向最近的距离是 $d$。考虑其实只有 $d$ 种 $x = \square.5$ 的竖线穿过这些奶牛，而 $1 = d - (d-1)$，所以我们很容易设计一种容斥：枚举竖线，如果这条竖线左右的奶牛分别有 $x$ 和 $y$ 只，产生答案贡献 $(2^x-1)(2^y-1)$；再强制性要求左边的奶牛严格远离这条线（和这条线的距离超过 $1$），如果这样左右奶牛分别有 $x$ 和 $y$ 只，产生答案贡献 $-(2^x-1)(2^y-1)$。甚至不需要任何数据结构维护。

后者就相对困难。如果不同队奶牛最近横向距离是 $d_1$，纵向距离是 $d_2$，那么由于 $1 = d_1d_2 - (d_1-1)d_2 - d_1(d_2-1) + (d_1-1)(d_2-1)$，我们可以采取和上文差不多的容斥手段。现在主要矛盾集中在容斥之后如何快速计算。不妨设我们的两条线分别是 $x = \alpha$ 和 $y = \beta$。不妨设这样的答案是 $f(\alpha,\beta)$。

按照惯例对第一维实行扫描线，维护 $g(x) = f(t,x)$ 的实时变化。用一个线段树维护当前 $g(x) = (2^l-1)(2^r-1) = 2^{l+r} - 2^l - 2^r +1$ 中四个项分别的和。发现移动一下竖线，顶多是对每一项乘或除以某个数。

注意，两方向都能分割的奶牛还分一三象限和二四象限两种情况。

于是就可以快乐的得出常数巨大的 $O(n \log n)$ 做法。只需要进行稍微的卡常即可通过。

> 常数有多大？每个点一共产生 $16$ 次线段树修改，每次线段树修改要带 $3$ 个值，所以是 $48$ 倍常数，堪比 $O(n \sqrt n)$。

代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e5+10,MOD=1e9+7,_2=(MOD+1)/2;
int n,x[MAXN],y[MAXN],pw[MAXN],inv[MAXN],ans,cnt[MAXN],cntx[MAXN],cnty[MAXN];
inline int kmod(const int v) {if(v>=MOD) return v-MOD;if(v<0) return v+MOD; return v;}
vector<int> pt[MAXN];
namespace DS {
	#define lson (k<<1)
	#define rson (k<<1|1)
	#define mid (l+r>>1)
	int t[MAXN<<2][3],tag[MAXN<<2][3];
	inline void apply(const int k,const int op,const int v) {
		if(v>0) t[k][op]=1ll*t[k][op]*pw[v]%MOD;
		else t[k][op]=1ll*t[k][op]*inv[-v]%MOD;
		tag[k][op]+=v;
		return ;
	}
	inline void push_down(const int k,const int l,const int r,const int op) {
		if(tag[k][op]) return apply(lson,op,tag[k][op]),apply(rson,op,tag[k][op]),tag[k][op]=0,void();
	}
	inline void update(const int k,const int l,const int r,const int x,const int y,const int v,const int op1,const int op2) {
		if(x<=l&&r<=y) return apply(k,op1,v),apply(k,op2,v),void();
		push_down(k,l,r,op1),push_down(k,l,r,op2);
		if(x<=mid) update(lson,l,mid,x,y,v,op1,op2);
		if(y>mid) update(rson,mid+1,r,x,y,v,op1,op2);
		t[k][op1]=kmod(t[lson][op1]+t[rson][op1]),t[k][op2]=kmod(t[lson][op2]+t[rson][op2]);
		return ;
	}
	inline void build(const int k,const int l,const int r) {
		tag[k][0]=tag[k][1]=tag[k][2]=0;
		if(l!=r) build(lson,l,mid),build(rson,mid+1,r),t[k][0]=kmod(t[lson][0]+t[rson][0]),t[k][1]=kmod(t[lson][1]+t[rson][1]),t[k][2]=kmod(t[lson][2]+t[rson][2]);
		else t[k][0]=1,t[k][1]=t[k][2]=pw[cnt[l]];
		return ;
	}
};
inline void getans(const int mul) {
	ll res=1ll*DS::t[1][2]-1ll*DS::t[1][0]-1ll*DS::t[1][1]+n;
	return res=res*mul%MOD,ans=kmod(ans+res),void();
}
inline void add(const int pos,const int op) {
	if(op==0) {for(auto y:pt[pos]) if(y-1>0) DS::update(1,1,n,1,y-1,1,0,2);}
	else {for(auto y:pt[pos]) if(y-2>0) DS::update(1,1,n,1,y-2,1,0,2);}
	return ;
}
inline void del(const int pos) {
	for(auto y:pt[pos]) DS::update(1,1,n,y,n,-1,1,2);
	return ;
}
class IO_helper{
private:
	static const int L = 1 << 16;
	char in_buf[L], *in_st, *out_st;

	char _getc(){
		if (in_st == out_st)
		{
			out_st = (in_st = in_buf) + fread(in_buf, 1, L, stdin);
			if (in_st == out_st) return EOF;
		}
		return *in_st++;
	}
public:
	template <typename IntType>
	IO_helper &operator>>(IntType &x){
		bool ok=0;
		char c; while ((c = _getc()) < '0' || c > '9')ok|=c=='-';
		for (x = 0; c >= '0' && c <= '9'; c = _getc())
			x = x * 10 + c - '0';
		x=(ok?-x:x);
		return *this;
	}
} IO;
int main() {
	IO>>n; ffor(i,1,n) IO>>x[i]>>y[i],cntx[x[i]]++,cnty[y[i]]++;
	pw[0]=1; ffor(i,1,n) pw[i]=1ll*pw[i-1]*2%MOD; inv[0]=1; ffor(i,1,n) inv[i]=1ll*inv[i-1]*_2%MOD;
	
	int tmp=0; ffor(i,1,n) tmp=tmp+cntx[i],ans=kmod(ans+1ll*(pw[tmp]-1)*(pw[n-tmp]-1)%MOD);
	tmp=0; ffor(i,1,n) tmp=tmp+cnty[i],ans=kmod(ans+1ll*(pw[tmp]-1)*(pw[n-tmp]-1)%MOD);
	tmp=0; ffor(i,1,n) ans=kmod(ans-1ll*(pw[tmp]-1)*(pw[n-tmp-cntx[i]]-1)%MOD),tmp=tmp+cntx[i];
	tmp=0; ffor(i,1,n) ans=kmod(ans-1ll*(pw[tmp]-1)*(pw[n-tmp-cnty[i]]-1)%MOD),tmp=tmp+cnty[i];
	
	ffor(i,1,n) pt[x[i]].push_back(y[i]),cnt[y[i]]++; ffor(i,1,n) cnt[i]+=cnt[i-1];
	DS::build(1,1,n); ffor(i,1,n) del(i),add(i,0),getans(-1);
	DS::build(1,1,n); ffor(i,1,n) del(i),getans(1),add(i,0);
	DS::build(1,1,n); ffor(i,1,n) del(i),add(i,1),getans(1);	
	DS::build(1,1,n); ffor(i,1,n) del(i),getans(-1),add(i,1);
	ffor(i,1,n) pt[i].clear(); ffor(i,1,n) pt[n-x[i]+1].push_back(y[i]);
	DS::build(1,1,n); ffor(i,1,n) del(i),add(i,0),getans(-1);
	DS::build(1,1,n); ffor(i,1,n) del(i),getans(1),add(i,0); 
	DS::build(1,1,n); ffor(i,1,n) del(i),add(i,1),getans(1); 
	DS::build(1,1,n); ffor(i,1,n) del(i),getans(-1),add(i,1);
	
	cout<<kmod(ans+ans);
	return 0;
}
```
