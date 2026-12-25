:::info[前言]
打洛谷公开赛，发现比赛主页写的“难度黄到蓝”于是直接倒序开题，看到这题之后 $5$ min 想出 $O(q\log V\log n)$ 解法，感觉很对，$1$ 小时写完 $200$ 多行交上去发现 T 飞了，发现没有卡过去的希望，遂弃赛。
:::

### 题目大意：

给定一个序列和若干种自定义二进制运算，维护在某个运算意义下的区间修改和区间查询。

### 做法：

一种做法是把每个数都拆位，开 $64$ 个线段树分别维护每一位。这样的话时间复杂度是 $O(q\log V\log n)$ 的。线段树常数很大，这样会超时。

考虑不对每个数拆位。发现我们不好维护在不同位有着不同操作的运算。所以：

我们把每个**修改操作**拆成三部分，分别对应三种二进制操作。具体地：

- 将 $g_1$ 为 $1$ 的位全部 `&` $k$ 的对应位。

- 将 $g_2$ 为 $1$ 的位全部 `|` $k$ 的对应位。

- 将 $g_3$ 为 $1$ 的位全部 `^` $k$ 的对应位。

其中 $k$ 为该修改操作的 $x$；$g_1,g_2,g_3$ 分别为该区间修改操作对应的运算中 $\texttt{A,O,X}$ 所占据的二进制位。例如，有运算 $\texttt{AOX}$，则 $g_1=100,g_2=010,g_3=001$（均在二进制意义下）。

对于**查询操作**，也是同理：

- 查询区间 `&` 和，记为 $w_1$，将之 `&` 上 $g_1$（只保留此操作对应位）。

- 查询区间 `|` 和，记为 $w_2$，将之 `&` 上 $g_2$。

- 查询区间 `^` 和，记为 $w_3$，将之 `&` 上 $g_3$。

将三部分的答案拼起来。$w_1+w_2+w_3$ 即为答案。

以上操作均可以使用线段树维护。具体实现见下方代码。

:::info[code]
```cpp
#include<bits/stdc++.h>
#define ls (u<<1)
#define rs ((u<<1)|1)
#define mid ((le+ri)>>1)
#define lp ls,le,mid
#define rp rs,mid+1,ri
using namespace std;
typedef long long ll;
ll a[500010];
struct sgt{
	ll a[2000010],b[2000010],c[2000010];// & | ^
	ll tx[2000010],tk[2000010],te[2000010];// xor tag / cover tag / cover tag exists pos
	inline void ch_cv(int u,int le,int ri,ll k,ll g){// g 为 1 的位全部覆盖为  k 的对应位
		tk[u]=(tk[u]&(~g))|(k&g);
		te[u]|=g;
		tx[u]=(tx[u]&(~g));
		a[u]=(a[u]&(~g))|(k&g);
		b[u]=(b[u]&(~g))|(k&g);
		if((ri-le+1)&1) c[u]=(c[u]&(~g))|(k&g);
		else c[u]=(c[u]&(~g));
	}
	inline void ch_ce(int u,int le,int ri,ll k,ll g){// g 为 1 的位全部异或上 k 的对应位 
		ll w=k&g;
		ll ta,tb;
		ta=(a[u]&(~w))|((~b[u])&w);
		tb=(b[u]&(~w))|((~a[u])&w);
		a[u]=ta;
		b[u]=tb;
		if((ri-le+1)&1){
			c[u]^=w;
		}
		tx[u]^=w;
	}
	inline void ch_ca(int u,int le,int ri,ll k,ll g){// g 为 1 的位全部 & 上 k 的对应位 
		ch_cv(u,le,ri,0,g&(~k));
	}
	inline void ch_cb(int u,int le,int ri,ll k,ll g){// g 为 1 的位全部 | 上 k 的对应位 
		ch_cv(u,le,ri,-1,g&k);
	}
	inline void push_down(int u,int le,int ri){
		if(te[u]){
			ch_cv(lp,tk[u],te[u]);
			ch_cv(rp,tk[u],te[u]);
			te[u]=0;
		}
		ch_ce(lp,tx[u],-1);
		ch_ce(rp,tx[u],-1);
		tx[u]=0;
	}
	inline void push_up(int u){
		a[u]=a[ls]&a[rs];
		b[u]=b[ls]|b[rs];
		c[u]=c[ls]^c[rs];
	}
	void upd_a(int u,int le,int ri,int x,int y,ll k,ll g){
		if(x<=le&&ri<=y){
			ch_ca(u,le,ri,k,g);
			return;
		}
		push_down(u,le,ri);
		if(x<=mid) upd_a(lp,x,y,k,g);
		if(y>mid) upd_a(rp,x,y,k,g);
		push_up(u);
	}
	void upd_b(int u,int le,int ri,int x,int y,ll k,ll g){
		if(x<=le&&ri<=y){
			ch_cb(u,le,ri,k,g);
			return;
		}
		push_down(u,le,ri);
		if(x<=mid) upd_b(lp,x,y,k,g);
		if(y>mid) upd_b(rp,x,y,k,g);
		push_up(u);
	}
	void upd_c(int u,int le,int ri,int x,int y,ll k,ll g){
		if(x<=le&&ri<=y){
			ch_ce(u,le,ri,k,g);
			return;
		}
		push_down(u,le,ri);
		if(x<=mid) upd_c(lp,x,y,k,g);
		if(y>mid) upd_c(rp,x,y,k,g);
		push_up(u);
	}
	ll que_a(int u,int le,int ri,int x,int y){
		if(x<=le&&ri<=y){
			return a[u];
		}
		push_down(u,le,ri);
		ll res=-1;
		if(x<=mid) res&=que_a(lp,x,y);
		if(y>mid) res&=que_a(rp,x,y);
		return res;
	}
	ll que_b(int u,int le,int ri,int x,int y){
		if(x<=le&&ri<=y){
			return b[u];
		}
		push_down(u,le,ri);
		ll res=0;
		if(x<=mid) res|=que_b(lp,x,y);
		if(y>mid) res|=que_b(rp,x,y);
		return res;
	}
	ll que_c(int u,int le,int ri,int x,int y){
		if(x<=le&&ri<=y){
			return c[u];
		}
		push_down(u,le,ri);
		ll res=0;
		if(x<=mid) res^=que_c(lp,x,y);
		if(y>mid) res^=que_c(rp,x,y);
		return res;
	}
	void build(int u,int le,int ri,ll s[]){
		if(le==ri){
			ch_cv(u,le,ri,s[le],-1);
			return;
		}
		build(lp,s);
		build(rp,s);
		push_up(u);
	}
}t;
int n,m,q;
char c[500010][65];
ll s[500010][3];
inline ll read(){
	ll x=0;
	char ch=getchar();
	while(!('0'<=ch&&ch<='9')){
		ch=getchar();
	}
	while('0'<=ch&&ch<='9'){
		x=x*10+ch-48;
		ch=getchar();
	}
	return x;
}
inline void get_re(int x){
	for(int i=0;i<=62;i++){
		c[x][i]=getchar();
		while(!('A'<=c[x][i]&&c[x][i]<='Z')){
			c[x][i]=getchar();
		}
	}
}
int main(){
	n=read(),m=read(),q=read();
	for(int i=1;i<=n;i++){
		a[i]=read();
	}
	t.build(1,1,n,a);
	for(int i=1;i<=m;i++){
		get_re(i);
		for(int j=0;j<=62;j++){
			if(c[i][j]=='A'){
				s[i][0]|=(1ll<<j);
			}
			else if(c[i][j]=='O'){
				s[i][1]|=(1ll<<j);
			}
			else if(c[i][j]=='X'){
				s[i][2]|=(1ll<<j);
			}
		}
	}
	while(q--){
		int op,l,r,p;
		ll x;
		op=read();
		if(op==1){
			l=read(),r=read(),p=read(),x=read();
			t.upd_a(1,1,n,l,r,x,s[p][0]);
			t.upd_b(1,1,n,l,r,x,s[p][1]);
			t.upd_c(1,1,n,l,r,x,s[p][2]);
		}
		else{
			l=read(),r=read(),p=read();
			ll w1=t.que_a(1,1,n,l,r)&s[p][0];
			ll w2=t.que_b(1,1,n,l,r)&s[p][1];
			ll w3=t.que_c(1,1,n,l,r)&s[p][2];
			printf("%lld\n",w1|w2|w3);
		}
	}
}
```

:::
