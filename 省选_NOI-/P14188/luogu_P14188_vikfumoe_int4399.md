一看范围 $n,q\le 10^6$，看来是让我 $O(n\log n)$ 做了。 

很容易想到拆位，但那样两个 $\log$ 复杂度受不了。考虑不拆位怎么做。

观察询问操作，是删掉一个数后的区间与，可以从高位到低位贪心地看在这一位删一个数后该位是否能从 $0$ 变成 $1$。于是就要维护那些位可以在**恰好**删掉一个数之后才是 $1$，也就是这个区间有哪些位出现次数为长度减一的。于是我们就需要维护区间与值（记为 $s$）和区间有哪些位出现次数为长度减一的（记为 $p$）。

考虑如何维护： 当一个区间长度为一时，$s=a_i，p=a_i\oplus inf $，其中 $inf=2^{63}-1$，也就是全集。

合并时，$s_u=s_{ls_u}\cap s_{rs_u},p_u=(s_{ls_u}\cap p_{rs_u})\cup(p_{rs_u}\cap s_{rs_u})$。也不难理解，恰少出现一次的数要么左边全出现，右边少一次；要么左边少一次，右边全出现。或起来即可。

修改时，单点改直接改到叶子然后 pushup 即可。区间与就打懒标记，下放就把所有元素与上懒标记即可。

查询时，就先查区间的 $p$ 值，找到最高位，然后再查询这个区间内唯一一个该位为 $0$ 的数，这个区间去掉这个数的与值即为答案。

代码：
```cpp
#include<bits/stdc++.h>
#define mid ((l+r)>>1)
#define P pair<long long,long long>
#define F first
#define S second
#define MP make_pair
using namespace std;
using ll=long long;
const ll N=1e6+5,INF=(1ull<<63)-1;
ll cnt,rt,n,q,ls[N<<1],rs[N<<1],s[N<<1],p[N<<1],tag[N<<1],a[N]; 
void pushup(ll u){s[u]=s[ls[u]]&s[rs[u]];p[u]=(p[ls[u]]&s[rs[u]])|(p[rs[u]]&s[ls[u]]);}
void pushdown(ll u,ll l,ll r){
    if(tag[u]==INF) return;
    s[ls[u]]&=tag[u],s[rs[u]]&=tag[u],tag[ls[u]]&=tag[u],tag[rs[u]]&=tag[u],p[ls[u]]&=tag[u],p[rs[u]]&=tag[u];
    if(l==mid) p[ls[u]]=s[ls[u]]^INF;if(r==mid+1) p[rs[u]]=s[rs[u]]^INF;
    tag[u]=INF;
}
void build(ll &u,ll l,ll r){
	u=++cnt,tag[u]=INF;if(l==r){s[u]=a[l],p[u]=INF^a[l];return;}
	build(ls[u],l,mid),build(rs[u],mid+1,r);
	pushup(u);
}
void modify(ll u,ll l,ll r,ll L,ll R,ll x){
	if(L<=l&&r<=R){s[u]&=x,p[u]&=x,tag[u]&=x;if(l==r) p[u]=s[u]^INF;return;}
	pushdown(u,l,r);
	if(L<=mid) modify(ls[u],l,mid,L,R,x);
	if(mid<R) modify(rs[u],mid+1,r,L,R,x);
	pushup(u);
} 
void change(ll u,ll l,ll r,ll pos,ll x){
	if(l==r){s[u]=x,p[u]=INF^s[u];return;}
	pushdown(u,l,r);
	if(pos<=mid) change(ls[u],l,mid,pos,x);
	else change(rs[u],mid+1,r,pos,x);
	pushup(u);
}
P query(ll u,ll l,ll r,ll L,ll R){
    if(R<L) return MP(INF,0);
	P tmp;if(L<=l&&r<=R) return MP(s[u],p[u]);pushdown(u,l,r);
    if(L<=mid&&mid<R){
        P a=query(ls[u],l,mid,L,R),b=query(rs[u],mid+1,r,L,R);
        tmp.F=a.F&b.F,tmp.S=(a.F&b.S)|(a.S&b.F);return tmp;
    }
    if(mid>=R) return query(ls[u],l,mid,L,R);
    return query(rs[u],mid+1,r,L,R);
} 
ll ask(ll u,ll l,ll r,ll L,ll R,ll pos){
    if(l==r) return l;pushdown(u,l,r);
    if(mid>=L&&(1ull<<pos&query(ls[u],l,mid,L,min(mid,R)).S)) return ask(ls[u],l,mid,L,R,pos);
    return ask(rs[u],mid+1,r,L,R,pos);
}
int main(){
	scanf("%lld%lld",&n,&q);
	for(ll i=1;i<=n;i++) scanf("%lld",&a[i]);
	build(rt,1,n);
	for(ll i=1,op,x,y,z;i<=q;i++){
		scanf("%lld%lld%lld",&op,&x,&y);
		if(op==1) scanf("%lld",&z),modify(1,1,n,x,y,z);
		else if(op==2) change(1,1,n,x,y);
		else{
            ll v=query(1,1,n,x,y).S,j=-1,pos;for(ll i=62;~i;i--) if(1ull<<i&v){j=i;break;}
            if(j==-1) printf("%lld\n",query(1,1,n,x,y).F);
            else pos=ask(1,1,n,x,y,j),printf("%lld\n",query(1,1,n,x,pos-1).F&query(1,1,n,pos+1,y).F);
        }
	} 
	return 0;
}
```
