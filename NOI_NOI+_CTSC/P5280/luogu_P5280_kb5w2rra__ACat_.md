观察一次修改会影响的点，我们进行分类。

![](https://cdn.luogu.com.cn/upload/image_hosting/9lw59eol.png)

* 一类点：白点  
他是**被半覆盖**的。
* 二类点：灰点  
他是**被全覆盖**的，且**可以**被遍历到。
* 三类点：棕点  
他是**被全覆盖**的，且**不可以**被遍历到。
* 四类点：黄点  
他是**未被覆盖**的，且**会**被 pushdown 到。
* 五类点：粉点  
他是**未被覆盖**的，且**不会** pushdown 到。

考虑到同类点拥有类似的性质，考虑 dp？  
设 $f_{i,j}$ 表示节点 $i$ 在 $2^j$ 棵线段树中，该节点被标记的棵数。

但发现在转移四类点时就不行了，缺少了一些值。

故设 $g_{i,j}$ 表示节点 $i$ 在 $2^j$ 棵线段树中，该节点的祖先包括自己有被标记的棵树。

对于一类点
$$
f_{i,j}=f_{i,j-1} + 0\\
g_{i,j}=g_{i,j-1} + 0
$$

对于二类点
$$
f_{i,j}=f_{i,j-1} + 2^{j-1}\\
g_{i,j}=g_{i,j-1} + 2^{j-1}
$$
对于三类点
$$
f_{i,j}=2f_{i,j-1}\\
g_{i,j}=g_{i,j-1} + 2^{j-1}
$$
对于四类点，**特别需要用 $g$ 来转移的**
$$
f_{i,j}=f_{i,j-1} + g_{i,j-1}\\
g_{i,j}=2g_{i,j-1}
$$
对于五类点
$$
f_{i,j}=2f_{i,j-1}\\
g_{i,j}=2g_{i,j-1}
$$

对于一二四类点，因为个数是 $O(\log n)$ 的，所以可以暴力维护。

对于三五类点，用懒标记维护即可。

这样就维护好每个点的值了。

除上面的外，再维护一下 $sf_i$ 表示 $i$ 子树内的总和，那么答案就是 $sf_1$。
:::success[代码]
```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define cint const int &
typedef long long ll;
using namespace std;
const int N=1e5+100;
const int mod=998244353;
ll sf[4*N],f[4*N],g[4*N];
ll mul[4*N],add[4*N];
ll Fmul[4*N];
ll mi[N];
int n,m,tot;
#define L (2*v)
#define R (2*v+1)
void fact(){
	mi[0]=1;
	for(int i=1;i<=m;i++) mi[i]=mi[i-1]*2%mod;
}
void Push(cint v,cint to){
	f[to]=f[to]*Fmul[v]%mod;
	g[to]=(g[to]*mul[v]%mod+add[v])%mod;
	Fmul[to]=Fmul[to]*Fmul[v]%mod;
	mul[to]=mul[to]*mul[v]%mod;
	add[to]=(add[to]*mul[v]%mod+add[v])%mod;
	sf[to]=sf[to]*Fmul[v]%mod;
}
void push(cint v){
	Push(v,L);
	Push(v,R);
	Fmul[v]=mul[v]=1,add[v]=0;
}
void modify(cint v,cint tl,cint tr,cint l,cint r){
	if(l>r){ //四类点 
		ll rf=f[v];
		f[v]=(f[v]+g[v])%mod;
		g[v]=2*g[v]%mod;
		sf[v]=(2*(sf[v]-rf+mod)%mod+f[v])%mod;
		Fmul[v]=Fmul[v]*2%mod;
		mul[v]=mul[v]*2%mod;
		add[v]=add[v]*2%mod;
	}else if(tl==l&&tr==r){ //二类点 
		ll rf=f[v];
		f[v]=(f[v]+mi[tot])%mod;
		g[v]=(g[v]+mi[tot])%mod;
		sf[v]=(2*(sf[v]-rf+mod)%mod+f[v])%mod;
		Fmul[v]=Fmul[v]*2%mod;
		add[v]=(add[v]+mi[tot])%mod;
	}else{ //一类点 
		push(v);
		int tm=(tl+tr)>>1;
		modify(L,tl,tm,l,min(tm,r));
		modify(R,tm+1,tr,max(tm+1,l),r);
		sf[v]=(sf[L]+sf[R]+f[v])%mod;
	}
}
#undef L
#undef R
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>m;
	fact(); 
	for(int i=1;i<=4*n;i++) mul[i]=Fmul[i]=1;
	for(int i=1;i<=m;i++){
		int op,l,r; cin>>op;
		if(op==1){
			cin>>l>>r;
			modify(1,1,n,l,r);
			tot++;
		}else{
			cout<<sf[1]<<"\n";
		}
	}
	return 0;
}
```
:::
