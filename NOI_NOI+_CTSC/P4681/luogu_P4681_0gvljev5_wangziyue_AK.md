# 思路历程
## 引言
这是我在模拟赛时切掉的题，那题模数为 $998244353$，现在来写篇题解，并提供我的思路历程。
## 思考过程（及模数为 $998244353$ 的做法）
首先，区间平方这件事乍一看很奇怪，直接做树形结构显然不大可做，也不像分块（~~因为大分块里没有这题~~），所以考虑是否存在能只做常数次的特性，比如说平方若干次后均会变成 $1$，然后不断平方数字不变，但是打表发现并没有。模拟赛中的题是对 $998244353$ 取模，考虑平方操作即为质数乘二，那么对 $a_i$ 平方 $x$ 次就会变成 $a_i^{2^x} \bmod 998244353$ 应用欧拉定理可以得到指数为 $2^x \bmod998244352$，考虑到 $998244352$ 不是质数且因数中存在二的幂次，猜测存在循环节，打表发现需 $23$ 步进入循环节，循环节长为 $24$，数论大师可以看出 $998244352=2^{23} \times 119$，所以需 $23$ 步进入循环节，而循环节则是 $2^i\bmod 119$ 的循环节。剩下的部分是平凡的，维护一棵线段树上每个节点的循环节上以及进入循环节前每一步的值，以及当前在循环节的哪个位置，区间平方即在循环节上后移并打上标记，合并即暴力把离进入循环节近的合到远的上的，因为进入循环节后由于循环节长度相同则合并依旧构成长度不变的循环节。
## 本题还需要的
这题模数范围很小，但并不是质数，不能应用欧拉定理，而且模数有 $20$ 个，唯一方便的点是模数范围很小，提供一种便利的方法：对 $1$ 至 $p-1$  每个数的平方找循环节，最后再合并为环长为最小公倍数的环，最后发现环长均不超过 $60$，入环所需步数均不超过 $10$ 步，而步数多开一定不会出错，可以直接设个十几左右。
## 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
typedef long long ll;
#define p2 (p<<1)
#define p3 ((p<<1)|1)
#define st 1,n,1
#define ls l,mid,p2
#define rs mid+1,r,p3
int mod,top,to;
struct xx{
	ll x[75];int wz; 
}tr[N<<2];
int a[N];
inline void pu(int p){
	xx l=tr[p2],r=tr[p3];
	if(l.wz>r.wz) swap(l,r);//考场上写反挂了60pts
	int nl=l.wz,nr=r.wz,la=l.wz;
	while(nl<=top){//入环前
		tr[p].x[nl]=l.x[nl]+r.x[nr];
		nl++,nr++;
		if(nr==top+1) nr=to;
	}
	if(la>to){
		nl=to;
		while(nl!=la){//环中
			tr[p].x[nl]=l.x[nl]+r.x[nr];
			nl++,nr++;
			if(nr==top+1) nr=to;
		}
	}
	tr[p].wz=l.wz;
}
int lz[N<<2];
inline void gai(int p,int x){//环shang后移x位
	lz[p]+=x;
	tr[p].wz+=x;
	int k=tr[p].wz-top;
	if(k<=0) return;//k:入环后多出的步数
	int hu=top-to+1;
	k=(k+hu-1)/hu;//hu环长
	tr[p].wz-=k*hu;
}
inline void pd(int p){
	if(!lz[p]) return;
	gai(p2,lz[p]),gai(p3,lz[p]);
	lz[p]=0;
}
void bld(int l,int r,int p){
	//memset(tr[p].x,0,sizeof(tr[p].x));
	if(l==r){
		tr[p].x[1]=a[l],tr[p].wz=1;
		for(int i=2;i<=top;i++){
			int x=tr[p].x[i-1];
			tr[p].x[i]=(1ll*x*x)%mod;
		}
		int x=tr[p].x[top];
		//if(tr[p].x[to]!=(1ll*x*x)%mod) printf("111\n");
		return;
	}
	int mid=(l+r)>>1;
	bld(ls),bld(rs);
	pu(p);
}
ll qiu(int l,int r,int p,int nl,int nr){
	if(l==nl&&r==nr) return tr[p].x[tr[p].wz];
	pd(p);
	int mid=(l+r)>>1,res;
	if(nr<=mid) res=qiu(ls,nl,nr);
	else if(nl>mid) res=qiu(rs,nl,nr);
	else res=qiu(ls,nl,mid)+qiu(rs,mid+1,nr);
	pu(p);
	return res;
}
void upd(int l,int r,int p,int nl,int nr){
	if(l==nl&&r==nr) return gai(p,1);
	int mid=(l+r)>>1;
	pd(p);
	if(nr<=mid) upd(ls,nl,nr);
	else if(nl>mid) upd(rs,nl,nr);
	else upd(ls,nl,mid),upd(rs,mid+1,nr);
	return pu(p);
}
map<int,int> mp;
inline int get(int x,int p){
	mp.clear();
	int nw=x,cnt=1;
	while(1){
		mp[nw]=cnt;
		nw=(1ll*nw*nw)%p;
		//printf("000 %d\n",nw);
		cnt++;
		if(mp[nw]) break;
	}
	return cnt-mp[nw];
}
int gcd(int x,int y){
	return y==0?x:gcd(y,x%y);
}
inline void lcm(int &x,int y){
	x=x/gcd(x,y)*y;
}
int n,q;
int main(){
	scanf("%d%d%d",&n,&q,&mod);
	int nw=1;
	for(int i=1;i<mod;i++) lcm(nw,get(i,mod));
	to=12,top=to+nw-1;
	for(int i=1;i<=n;i++) scanf("%d",&a[i]);
	bld(st);
	int op,l,r;
	for(int i=1;i<=q;i++){
		scanf("%d%d%d",&op,&l,&r);
		if(op==1) upd(st,l,r);
		else printf("%lld\n",qiu(st,l,r));
	}	
	return 0;
}
```
