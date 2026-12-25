## 0

[题目传送门](https://www.luogu.com.cn/problem/P12029)。

题意：对长为 $n$ 的 01 序列先进行 $m$ 次区间反转（0 变 1，1 变 0），再询问 $q$ 次区间长为 $k$ 的字典序最大的子序列，用二进制表示，对 $10^9+7$ 取模。$n\le10^9,m,q\le2\times10^5$。

## 1

字典序最大，一定是能取 1 就取。所以如果区间里 1 的个数不少于 $k$，那么答案一定是 $2^k-1$。

如果没有这么多 1，那么一定是取前面的 1，后面 01 混杂的部分一定是原序列的连续子串。

既然把所有的 1 都取了，那么后面取的 0 的个数就是确定的，考虑线段树二分求出后面的这个连续子串的左边界。

区间反转、区间求 1 的个数、等操作可以用线段树维护，因为 $n$ 很大，考虑离线下来离散化，需要十分注意区间边界信息。

## 2

::::info[code]
```cpp
#include<bits/stdc++.h>
constexpr int rSiz=1<<21;
char rBuf[rSiz],*p1=rBuf,*p2=rBuf;
#define gc() (p1==p2&&(p2=(p1=rBuf)+fread(rBuf,1,rSiz,stdin),p1==p2)?EOF:*p1++)
template<class T>void rd(T&x){
	char ch=gc();
	for(;ch<'0'||ch>'9';ch=gc());
	for(x=0;ch>='0'&&ch<='9';ch=gc())
		x=(x<<1)+(x<<3)+(ch^48);
}
constexpr int _=2e6+5,M=2e5,mod=1e9+7;
int pp[_],wp[_];
void init(){
	pp[0]=wp[0]=1;
	for(int i=1;i<=M;i++)pp[i]=(pp[i-1]<<1)%mod;
	for(int i=1;i<=M;i++)wp[i]=1ll*wp[i-1]*pp[M]%mod;
}
int pw(int x){return 1ll*wp[x/M]*pp[x%M]%mod;}
int n,m,q,V;
int rt,cnt,c[_];
struct query{int l,r,k;}a[_],b[_];
#define mid ((l+r)>>1)
struct node{int len,cnt,val,tag;}t[_<<2];
void Add(int x){
	t[x].cnt=t[x].len-t[x].cnt;
	t[x].tag^=1;
}
void preBld(int x,int l,int r){
	t[x].len=c[r]-c[l-1];
	t[x].cnt=t[x].val=t[x].tag=0;
	if(l==r)return;
	preBld(x<<1,l,mid);
	preBld(x<<1|1,mid+1,r);
}
void Chg(int x,int l,int r,int L,int R){
	if(L<=l&&r<=R)return Add(x),void();
	if(t[x].tag)Add(x<<1),Add(x<<1|1),t[x].tag=0;
	if(L<=mid)Chg(x<<1,l,mid,L,R);
	if(R>mid)Chg(x<<1|1,mid+1,r,L,R);
	t[x].cnt=t[x<<1].cnt+t[x<<1|1].cnt;
}
void Bld(int x,int l,int r){
	if(l==r)return t[x].val=t[x].cnt?pw(t[x].len)-1:0,void();
	if(t[x].tag)Add(x<<1),Add(x<<1|1),t[x].tag=0;
	Bld(x<<1,l,mid);Bld(x<<1|1,mid+1,r);
	t[x].val=(1ll*t[x<<1].val*pw(t[x<<1|1].len)+t[x<<1|1].val)%mod;
}
std::vector<std::pair<int,std::pair<int,int> > >d;
int Qry(int x,int l,int r,int L,int R,bool o){
	if(L<=l&&r<=R){
		if(o)d.push_back({x,{l,r}});
		return t[x].cnt;
	}
	int cnt=0;
	if(L<=mid)cnt=Qry(x<<1,l,mid,L,R,o);
	if(R>mid)cnt+=Qry(x<<1|1,mid+1,r,L,R,o);
	return cnt;
}
int Ask(int x,int l,int r,int v){
	if(l==r)return l;
	if(v<=t[x<<1|1].len-t[x<<1|1].cnt)return Ask(x<<1|1,mid+1,r,v);
	else return Ask(x<<1,l,mid,v-(t[x<<1|1].len-t[x<<1|1].cnt));
}
int Req(int x,int l,int r,int L,int R){
	if(L<=l&&r<=R)return 1ll*t[x].val*pw(c[R]-c[r])%mod;
	int val=0;
	if(L<=mid)val=Req(x<<1,l,mid,L,R);
	if(R>mid)val=(val+Req(x<<1|1,mid+1,r,L,R))%mod;
	return val;
}
int main(){
//	freopen("a.in","r",stdin);
	init();
	rd(n),rd(m),rd(q);
	for(int i=1;i<=m;i++){
		rd(a[i].l),rd(a[i].r),a[i].k=0;
		c[++V]=a[i].l;c[++V]=a[i].l-1;
		c[++V]=a[i].r;c[++V]=a[i].r+1;
	}
	for(int i=1;i<=q;i++){
		rd(b[i].l),rd(b[i].r),rd(b[i].k);
		c[++V]=b[i].l;c[++V]=b[i].l-1;
		c[++V]=b[i].r;c[++V]=b[i].r+1;
	}
	std::sort(c+1,c+V+1);
	V=std::unique(c+1,c+V+1)-c-1;
	preBld(1,1,V);
	for(int i=1;i<=m;i++){
		a[i].l=std::lower_bound(c+1,c+V+1,a[i].l)-c;
		a[i].r=std::lower_bound(c+1,c+V+1,a[i].r)-c;
		Chg(1,1,V,a[i].l,a[i].r);
	}
	Bld(1,1,V);
	for(int i=1;i<=q;i++){
		b[i].l=std::lower_bound(c+1,c+V+1,b[i].l)-c;
		b[i].r=std::lower_bound(c+1,c+V+1,b[i].r)-c;
		d.clear();
		int cnt=Qry(1,1,V,b[i].l,b[i].r,1);
		if(cnt>=b[i].k)printf("%d\n",pw(b[i].k)-1);
		else{
			int pos=0,tmp=cnt;cnt=b[i].k-cnt;
			std::reverse(d.begin(),d.end());
			for(auto pr:d){
				int x=pr.first,l=pr.second.first,r=pr.second.second,tp=cnt;
				cnt-=t[x].len-t[x].cnt;
				if(cnt<=0){pos=Ask(x,l,r,tp);break;}
			}
			cnt=tmp-Qry(1,1,V,pos,b[i].r,0);
			//tmp 个 1，左侧有 cnt 个 1 
			int val=(1ll*(pw(cnt)-1)*pw(b[i].k-cnt)+Req(1,1,V,pos,b[i].r))%mod;
//			printf("%d %d %d %d %d %d %d\n",b[i].l,b[i].r,b[i].k,tmp,cnt,pos,c[pos]);
			printf("%d\n",val);
		}
	}
}
```
::::
