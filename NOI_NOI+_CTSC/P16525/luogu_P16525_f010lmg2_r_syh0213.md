给出一种比较好想的双 $\log$ 解法。

## 思路
我们令 $z_a = \sum_{i=2}^n \max(a_i-a_{i-1},0)$，有结论 $f(a) = z_a-a_n$，证明如下：
:::info[证明]
因为我们只能减少值，所以 $0 \le p \le \min_{i=1}^n a_i$。\
因为如果想要让 $p$ 减少可以通过减 $[1,n]$ 免费实现，所以 $p$ 取 $\min_{i=1}^n a_i$ 一定最优。

令 $b_i=a_i-\min_{i=1}^n a_i$，所以 $b_i \ge 0$ 且 $\min_{i=1}^n b_i = 0$。\
现在问题转变成了求将 $b$ 清空的最小付费次数。\
因为右侧后缀最多免费减连续的 $b_n$ 次，剩下只能依靠付费操作。\
因为 $\min_{i=1}^n b_i = 0$，所以有 $z_b = \sum_{i=2}^n \max(b_i-b_{i-1},0) \ge b_n$ 并且可以构造到下界，因此 $m = z_b - b_n$。

所以 $f(a) = m - \min_{i=1}^n a_i = z_b - b_n - \min_{i=1}^n a_i$。\
因为 $b_i-b_{i-1} = a_i - a_{i-1}$ 且 $b_n=a_n-\min_{i=1}^n a_i$。\
所以 $f(a) = z_a - a_n$。
:::

对于一个区间 $[l,r]$，记区间长度 $len=r-l+1$，值域 $w_i = v_{i+l-1}$。\
我们要枚举所有 $0 \le a_i \le w_i$，求：
$$
\sum_a \left( \sum_{i=2}^{len} \max(a_i-a_{i-1},0)-a_{len} \right)
$$

我们先提取出总乘积 $P = \prod_{i=1}^{len}(w_i+1)$。\
然后我们定义：
$$
T(x,y)=\sum_{i=0}^x \sum_{j=0}^y \max(j-i,0) \\
g(x,y)=\frac{T(x,y)}{(x+1)(y+1)}
$$
在序列中相邻两项的贡献为 $P\cdot g(w_{i-1},w_i)$。\
最后一项的贡献为 $P\cdot \frac{w_{len}}{2}$。

所以区间的答案为 $P\left(\sum_{i=2}^{len} g(w_{i-1},w_i)-\frac{w_{len}}{2}\right)$。

我们再将上述 $T(x,y)$ 的表达式转换成：
$$
T(x,y) = 
\begin{cases}
\dfrac{y(y+1)(y+2)}{6} & y \le x \\
\dfrac{y(y+1)(y+2)-(y-x-1)(y-x)(y-x+1)}{6} & y>x
\end{cases}
$$

现在我们用线段树维护区间 $p=\prod (v_i+1)$，区间 $d=\sum g(v_{i-1},v_i)$ 和区间的左右端点值。\
区间覆盖时，$p=(x+1)^{len},d=(len-1) \cdot g(x,x)$。\
最后的答案就是 $p (d - \frac{w_r}{2})$。\
合并左右儿子记得加上之间的贡献。

线段树加快速幂，$O((n+q) \log n \log V)$，跑得很快。

:::success[代码]
```
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+5;
const int mod=1e9+7;
const int ni2=5e8+4;//2的逆元 
const int ni6=166666668;//6的逆元
int n,q,a[N];

int fpow(int x,int y){//快速幂 
	int res=1;
	while(y){
		if(y&1) res=res*x%mod;
		x=x*x%mod;y>>=1;
	}
	return res;
}

int calc(int x,int y,int nx,int ny){//g(x,y) 
	int e=y-x-1;
	if(y<=x) return y*(y+1)%mod*(y+2)%mod*ni6%mod*nx%mod*ny%mod;
	return (y*(y+1)%mod*(y+2)%mod-e*(e+1)%mod*(e+2)%mod+mod)%mod*ni6%mod*nx%mod*ny%mod;
}

struct node{
	int p,d;//prod (v_i+1)，\sum g(v_i,v_i+1)
	int lc,rc,nl,nr;//左右端点及逆元 
	int tag,ntag;//懒标记及逆元 
	
	node operator +(const node& o)const{
		if(p==-1) return o;
		if(o.p==-1) return *this;
		node c={p*o.p%mod,0,lc,o.rc,nl,o.nr,-1,0};
		c.d=(d+o.d+calc(rc,o.lc,nr,o.nl))%mod;
		return c;
	}
	
}z;

struct tree{//线段树 
	node tr[N<<2];
	
	void build(int v,int l,int r){//建树 
		if(l==r){
			tr[v].p=(a[l]+1)%mod;
			tr[v].lc=tr[v].rc=a[l];
			tr[v].nl=tr[v].nr=fpow(a[l]+1,mod-2);
			tr[v].tag=-1;
			return;
		}
		int mid=(l+r)>>1;
		build(v*2,l,mid);
		build(v*2+1,mid+1,r);
		tr[v]=tr[v*2]+tr[v*2+1];
	}
	
	void pt(int v,int len,int x,int nx){
		tr[v].p=fpow(x+1,len);
		tr[v].d=(len-1)*calc(x,x,nx,nx)%mod;
		tr[v].lc=tr[v].rc=x;
		tr[v].nl=tr[v].nr=nx;
		tr[v].tag=x;tr[v].ntag=nx;
	}
	
	void push_down(int v,int l,int r){
		if(tr[v].tag==-1) return;
		int mid=(l+r)>>1;
		pt(v*2,mid-l+1,tr[v].tag,tr[v].ntag);
		pt(v*2+1,r-mid,tr[v].tag,tr[v].ntag);
		tr[v].tag=-1;
	}
	
	void updata(int v,int l,int r,int L,int R,int x,int nx){//区间覆盖 
		if(l>R||L>r) return;
		if(L<=l&&r<=R){pt(v,r-l+1,x,nx);return;}
		push_down(v,l,r);
		int mid=(l+r)>>1;
		updata(v*2,l,mid,L,R,x,nx);
		updata(v*2+1,mid+1,r,L,R,x,nx);
		tr[v]=tr[v*2]+tr[v*2+1];
	}
	
	node query(int v,int l,int r,int L,int R){//区间查询 
		node c;c.p=-1;
		if(l>R||L>r) return c;
		if(L<=l&&r<=R) return tr[v];
		push_down(v,l,r);
		int mid=(l+r)>>1;
		return query(v*2,l,mid,L,R)+query(v*2+1,mid+1,r,L,R);
	}
}seg;

signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin >> n >> q;
	for(int i=1;i<=n;i++) cin >> a[i];
	seg.build(1,1,n);
	
	while(q--){
		int op,l,r,x;
		cin >> op >> l >> r;
		if(op==1){
			cin >> x;
			seg.updata(1,1,n,l,r,x,fpow(x+1,mod-2));
		}else{
			z=seg.query(1,1,n,l,r);
			cout << (z.p*z.d%mod-z.p*z.rc%mod*ni2%mod+mod)%mod << '\n';
		}
	}
	return 0;
}
```
:::
