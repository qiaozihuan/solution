打表发现，在节点数 $n \le 10^{18}$ 时，树高 $h \le 10$。

于是可以考虑暴力跳树高去维护节点的信息。

---

先考虑如何维护要求的值：

要求维护的是位运算，所以可以按位考虑如何维护。

- 对于一个询问的点 $x$，考虑维护第 $k$ 位。若 $x$ 到根的链上点进行过的修改中，存在修改的数第 $k$ 位为 $1$，根据按位或的性质，则以 $x$ 为根的子树内的点权的第 $k$ 位均为 $1$，知道子树的大小后就可以计算出该位的贡献。

- 若不存在修改的数第 $k$ 位为 $1$，则该位需根据子树中的权去计算。考虑在修改中进行维护。

  每次修改中，我们可以计算出该子树内的每一位的 $1$ 的数量（事实上因为维护的是异或和，只需记录下每一位的 $1$ 的个数奇偶性），也可以根据子树大小计算出修改后的 $1$ 的数量（也为数量的奇偶性）。后可以计算出修改后的差量，对该节点到根的链进行暴力的修改。

---

在维护修改和查询中，我们需知道节点 $p$ 的父亲和子树大小。

对于求节点 $p$ 的父亲，我们可以计算出 $p$ 在该深度中节点编号的排名，根据树生成的规律，我们可以二分父亲的编号。设该比该节点深度少 $1$ 的点的数量为 $cnt$，则单次时间复杂度为 $O(h+\log cnt)$，其中，$O(\sum_{i=1}^h \log cnt)=200$。

对于求节点 $p$ 的子树大小，我们可以计算出子树在该层的节点编号区间，可以累加区间大小求得子树大小。时间复杂度 $O(h)$。

---

单次查询的复杂度为 $O(h^2+h\log cnt)$，修改的复杂度为 $O(h^2+h\log cnt)$，实际有值的点只有 $O(qh)$ 个。

注意节点的编号可以达到 $10^{18}$，但前 $7$ 层的点的编号不超过 $2.6\times10^6$，在前 $7$ 层用数组，对于后面三层，用哈希，这样做会跑得更快。

```cpp

#include<bits/stdc++.h>
#define ll __int128
#define LL long long
using namespace std;
const int N=1e6+5,N_=2.6e6+5;
ll n;
int q;
int tot;
ll l[N],r[N];
ll cnt;
ll a[N_],s[N_];
ll lim=2.6e6;
const int len=5e6+7;
struct hash_table{
	bitset<len+5> in;
	ll key[len+5];
	ll val[len+5];
	int find(ll x){
		int i=x%len;
		while(in[i]&&key[i]!=x){
			i=(i+1)%len;
		}
		if(key[i]==x) return 1;
		else return 0;
	}
	int gt(ll x){
		int i=x%len;
		while(in[i]&&key[i]!=x){
			i=(i+1)%len;
		}
		in[i]=1;
		key[i]=x;
		return i;
	}
	ll& operator[](ll x){
		return val[gt(x)];
	}
}mp_a,mp_s;
namespace IO {
	const int SIZE=1<<21;
	static char ibuf[SIZE],obuf[SIZE],*iS,*iT,*oS=obuf,*oT=oS+SIZE-1;
	char c;
	bool f;
#define getchar() (IO::iS==IO::iT?(IO::iT=(IO::iS=IO::ibuf)+fread(IO::ibuf,1,IO::SIZE,stdin),(IO::iS==IO::iT?EOF:*IO::iS++)):*IO::iS++)
	template<typename T>
	inline void read(T&x) {
		for(f=1,c=getchar(); c<48||c>57; c=getchar())f^=c=='-';
		for(x=0; c<=57&&c>=48; c=getchar()) x=(x<<1)+(x<<3)+(c&15);
		x=f?x:-x;
	}
}
using IO::read;
void init() {
	tot=1;
	l[tot]=r[tot]=1;
	cnt=1;
	while(cnt<n) {
		ll len=(l[tot]+r[tot])*(r[tot]-l[tot]+1)/2;
		len=min(len,(n-cnt));
		ll L=cnt+1;
		ll R=cnt+len;
		cnt+=len;
		tot++;
		l[tot]=L;
		r[tot]=R;
	}
	return;
}
ll get_siz(ll x) {
	int d=1;
	while(r[d]<x) {
		d++;
	}
	ll lft=x,rgt=x;
	ll res=1;
	while(d<tot) {
		ll l_=((l[d]+lft-1)*(lft-l[d])>>1)+l[d+1];
		ll len=(lft+rgt)*(rgt-lft+1)>>1;
		ll r_=l_+len-1;
		if(n<l_) break;
		r_=min(r_,n);
		lft=l_;
		rgt=r_;
		res+=(rgt-lft+1);
		d++;
	}
	return res;
}
ll get_fa(ll x) {
	int d=1;
	while(r[d]<x) {
		d++;
	}
	ll res=(x-l[d]+1);
	ll L_=l[d-1],R_=r[d-1];
	ll y=r[d-1];
	while(L_<=R_) {
		ll mid=(L_+R_)>>1;
		if(res<=((l[d-1]+mid)*(mid-l[d-1]+1)>>1)) {
			R_=mid-1;
			y=mid;
		} else {
			L_=mid+1;
		}
	}
	return y;
}
void upd_a(ll x,ll c) {
	if(x<=lim) {
		a[x]|=c;
	} else {
		mp_a[x]|=c;
	}
	return;
}
void upd_s(ll x,ll c) {
	if(x<=lim) {
		s[x]^=c;
	} else {
		mp_s[x]^=c;
	}
	return;
}
ll qry_a(ll x) {
	if(x<=lim) {
		return a[x];
	} else {
		if(!mp_a.find(x)) {
			return 0ll;
		} else {
			return mp_a[x];
		}
	}
}
ll qry_s(ll x) {
	if(x<=lim) {
		return s[x];
	} else {
		if(!mp_s.find(x)) {
			return 0ll;
		} else {
			return mp_s[x];
		}
	}
}
ll Qry(ll x){
	ll res=0;
	ll siz=get_siz(x);
	ll S=qry_s(x);
	
	while(x!=1) {
		res|=qry_a(x);
		x=get_fa(x);
	}
	res|=qry_a(1);
	
	ll r_=(1ll<<60)-1-res;
	ll Ans=(r_&S);
	if(siz&1){
		Ans+=res;
	}
	return Ans;
}
int main() {
	read(n);
	read(q);
	init();
	while(q--) {
		int op;
		read(op);
		if(op==1) {
			ll x,c;
			read(x);
			read(c);
			
			ll res=Qry(x);
			ll siz=get_siz(x);
			
			ll C=0;
			if(siz&1){
				C=c;
			}else{
				C=0;
			}
			C=(c&(C^res));
			upd_a(x,c);
			
			upd_s(x,C);
			while(x!=1) {
				x=get_fa(x);
				upd_s(x,C);
			}
		}
		if(op==2) {
			ll x;
			read(x);
			ll Ans=Qry(x);
			printf("%lld\n",(LL)Ans);
		}
	}
	return 0;
}
```
