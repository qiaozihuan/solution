区间 $k$ 次方和这个东西上次见到还是珂朵莉树模板，自然考虑直接用珂朵莉树维护，可是这个操作不能保证区间全部被推平，但是感性的想一想，$u,v$ 都是随机的那应该每次能推平 $\frac{1}{3}$ 的区间，大概能做，写出来后发现第 10 个点不到 2s 过了，但是第 8 个点过不去。把珂朵莉树形态输出观察发现，区间数量一般不超过 $500$，但是把他们全快速幂的复杂度很大，发现这些区间相同的数很多，于是把一次询问相同值的快速幂记忆化一下，能够通过本题。

```cpp
#include<iostream>
#include<cstdio>
#include<set>
#define sint set<node>::iterator 
using namespace std;
int read(){
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
const int N=100010;
int n,m,a[N],b[N];
struct node{
	int l,r;
	mutable int v;
	node(int l=0,int r=0,int v=0):l(l),r(r),v(v){}
	bool operator < (const node &a)const{
		return l<a.l;
	}
}st[N];int tt;
set<node>s;
sint spl(int p){
	sint it=prev(s.upper_bound(node(p)));
	if(it->l==p)return it;
	int L=it->l,R=it->r,V=it->v;
	s.erase(it);
	s.insert(node(L,p-1,V));
	return s.insert(node(p,R,V)).first;
}
void asn(int l,int r,int u,int v,int w){
	sint ir=spl(r+1),il=spl(l);tt=0;
	for(sint it=il;it!=ir;it++){
		st[++tt]=*it;
		if(u<=st[tt].v&&st[tt].v<=v)st[tt].v=w;
	}
	s.erase(il,ir);
	int x=0;
	for(int i=1;i<=tt;i++){
		if(i==1||st[i].v!=st[i-1].v){
			if(x)s.insert(node(x,st[i-1].r,st[i-1].v));
			x=st[i].l;
		}
	}
	s.insert(node(x,r,st[tt].v));
}
int ksm(int p,int k,int mod){
	int q=p;
	if(b[q]==mod)return a[q];
	int x=1;
	while(k){
		if(k&1)x=1ll*x*p%mod;
		p=1ll*p*p%mod;
		k>>=1;
	}
	a[q]=x,b[q]=mod;
	return x;
}
int qry(int l,int r,int x,int y){
	sint ir=spl(r+1),il=spl(l);int cnt=0;
	for(sint it=il;it!=ir;it++){
		cnt=(cnt+1ll*ksm(it->v,x,y)*(it->r-it->l+1))%y;
	}
	return cnt;
}
int main(){
//	freopen("P7134.in","r",stdin);
	n=read(),m=read();
	for(int i=1;i<=n;i++){
		s.insert(node(i,i,read()));
	}
	int ans=0;
	while(m--){
		int op=read(),l=read(),r=read(),u=read(),v=read();
		if(op==0)asn(l,r,u,v,read());
		else ans^=qry(l,r,u,v);
	}
	cout<<ans<<"\n";
//	int res=0,lt=0,rr=0;
//	for(sint it=s.begin();it!=s.end();it++){
//		cout<<it->l<<" "<<it->r<<" "<<it->v<<"\n";
//		res++;rr+=(lt==it->v);lt=it->v;
//	}
//	cout<<res<<" "<<rr<<"\n";
	return 0;
}
```
