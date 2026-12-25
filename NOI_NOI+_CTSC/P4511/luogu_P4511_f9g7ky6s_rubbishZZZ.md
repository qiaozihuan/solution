## P4511 [CTSC2015] 日程管理



### 题意：

- 有 $n$ 天和若干个任务，每个任务形如 $(t,x)$，表示如果在第 $t$ 天及之前完成就可以获得 $x$ 的价值，每天只能做一个任务。

  有 $m$ 次修改，形如插入或删除一个任务，求每次修改后的答案。

  $n,m\leq 300000$。





### 解法：

- 我们换一种表述方式，若我们做了 $(t,x)$ 这个任务，我们就令它是在第 $t$ 天做的，合法当且仅当对于任意一个 $i$，前 $i$ 天做的任务数量 $\leq i$。

  考虑加入 $(t,x)$，如果可以直接加入就加入，否则我们可能可以替换一个已有的更小的任务。

  这个被替换的任务 $(t',x')$ 需要满足什么呢？我们记前 $i$ 减去前 $i$ 天的任务数为 $c_i$。由于我们不能直接插入，说明 $\min\limits_{i=t}^n(c_i)=0$。删除 $(t',x')$ 后需要使得 $\min\limits_{i=t}^n(c_i)\gt 0$，则 $t'$ 需要 $\leq$ $t$ 右侧第一个 $c_i=0$ 的位置。

  具体的，设 $R$ 是最小的满足 $x\geq t\land c_{x}=0$ 的位置，$(t',x')$ 需满足 $t'\leq R,x'\lt x$ 且 $x'$ 尽可能小。

  接下来考虑删除操作，删除一个 $(t,x)$。

  如果存在一个没有被加入的 $(t,x)$ 就直接删除就行了，否则 $(t,x)$ 从选到不选，可能会加入某个新的 $(t',x')$。

  新的 $(t',x')$ 需要满足什么呢？我们记 $L$ 是最小的满足后缀 $c$ 全部 $\gt 0$ 的位置，则 $(t',x')$ 是满足 $t'\geq L$ 并且 $x'$ 尽可能大。

  可以通过线段树上二分求得 $L,R$，我们还需要维护被插入元素、未插入元素，$t$ 对应区间 $x$ 的最小、最大值，可以通过线段树维护。

  特别的，对于同一个 $t$ 的任务，我们需要写一个 multiset 以应对重复的 $(t,x)$。

  复杂度 $O(n\log^2 n)$。



### 代码：

```cpp
#include<bits/stdc++.h>
//#include<ext/pb_ds/assoc_container.hpp>
#define pii pair<int,int>
#define fi first
#define se second
#define MP make_pair
#define int long long
#define rep(i,j,k) for(int i=(j);i<=(k);i++)
#define per(i,j,k) for(int i=(j);i>=(k);i--)
#define SZ(v) (int)v.size()
#define ALL(v) v.begin(),v.end()
#define eb emplace_back
#define ep emplace
#define FIO(x) freopen(#x".in","r",stdin);freopen(#x".out","w",stdout);
typedef long long ll;
typedef unsigned long long ull;
typedef double db;
typedef long double ldb;
//typedef __int128 lll;
//typedef unsigned __int128 ulll;
using namespace std;
//using namespace __gnu_pbds;
bool Mbe;

//char buf[1<<20],*p1,*p2;
//#define getchar() (p1 == p2 && (p2 = (p1 = buf) + fread(buf,1,1<<20,stdin), p1 == p2) ? 0 : *p1++)
int read(){
	int s=0,f=1;
	char c=getchar();
	while(c<'0'||c>'9')f^=(c=='-'),c=getchar();
	while(c>='0'&&c<='9')s=s*10+c-'0',c=getchar();
	return f?s:-s;
}
template<typename T>void chkmin(T&x,T y){if(y<x)x=y;}
template<typename T>void chkmax(T&x,T y){if(y>x)x=y;}
//int fplus(int x,int y){return x+y>=mod?x+y-mod:x+y;}
//void Fplus(int&x,int y){x=fplus(x,y);}
//int fminus(int x,int y){return x-y<0?x+mod-y:x-y;}
//void Fminus(int&x,int y){x=fminus(x,y);}

const int N=300005,inf=0x3f3f3f3f3f3f3f3f;
int n,m,ans;
char op[3];
struct SGT1{
	pii mn[N<<2];
	int tag[N<<2];
	void push(int t,int v){
		mn[t].fi+=v,tag[t]+=v;
	}
	void pushdown(int t){
		if(tag[t]){
			push(t<<1,tag[t]);
			push(t<<1|1,tag[t]);
			tag[t]=0;
		}
	}
	void pushup(int t){
		mn[t]=min(mn[t<<1],mn[t<<1|1]);
	}
	void build(int l,int r,int t){
		mn[t]=MP(l,l);
		if(l==r)return;
		int mid=(l+r)>>1;
		build(l,mid,t<<1);
		build(mid+1,r,t<<1|1);
	}
	void upd(int l,int r,int L,int R,int v,int t){
		if(L<=l&&r<=R)return push(t,v),void();
		int mid=(l+r)>>1;
		pushdown(t);
		if(mid>=L)upd(l,mid,L,R,v,t<<1);
		if(mid<R)upd(mid+1,r,L,R,v,t<<1|1);
		pushup(t);
	}
	int qry(int l,int r,int L,int R,int t){
		if(L<=l&&r<=R)return mn[t].fi;
		int mid=(l+r)>>1,res=inf;
		pushdown(t);
		if(mid>=L)res=qry(l,mid,L,R,t<<1);
		if(mid<R)chkmin(res,qry(mid+1,r,L,R,t<<1|1));
		return res;
	}
	int srhr(int l,int r,int t){
		if(l==r)return mn[t].fi?l:l+1;
		int mid=(l+r)>>1;
		pushdown(t);
		if(!mn[t<<1|1].fi)return srhr(mid+1,r,t<<1|1);
		return srhr(l,mid,t<<1);
	}
	pii srhl(int l,int r,int L,int R,int t){
		if(L<=l&&r<=R)return mn[t];
		int mid=(l+r)>>1;
		pushdown(t);
		if(mid>=L&&mid<R)return min(srhl(l,mid,L,R,t<<1),srhl(mid+1,r,L,R,t<<1|1));
		if(mid>=L)return srhl(l,mid,L,R,t<<1);
		return srhl(mid+1,r,L,R,t<<1|1);
	}
}sgt1;
struct SGT2{
	pii mx[N<<2];
	multiset<int>s[N];
	void pushup(int t){
		mx[t]=max(mx[t<<1],mx[t<<1|1]);
	}
	void upd(int l,int r,int p,int v,int t){
		if(l==r){
			if(v>0)s[l].insert(v);
			else s[l].erase(s[l].find(-v));
			mx[t]=s[l].empty()?MP(0ll,0ll):MP(*prev(s[l].end()),l);
			return;
		}
		int mid=(l+r)>>1;
		if(mid>=p)upd(l,mid,p,v,t<<1);
		else upd(mid+1,r,p,v,t<<1|1);
		pushup(t);
	}
	pii qry(int l,int r,int L,int R,int t){
		if(L<=l&&r<=R)return mx[t];
		int mid=(l+r)>>1;
		if(mid>=L&&mid<R)return max(qry(l,mid,L,R,t<<1),qry(mid+1,r,L,R,t<<1|1));
		if(mid>=L)return qry(l,mid,L,R,t<<1);
		return qry(mid+1,r,L,R,t<<1|1);
	}
}sgt2;
int flag;
struct SGT3{
	pii mn[N<<2];
	multiset<int>s[N];
	void pushup(int t){
		mn[t]=min(mn[t<<1],mn[t<<1|1]);
	}
	void build(int l,int r,int t){
		mn[t]=MP(inf,0);
		if(l==r)return;
		int mid=(l+r)>>1;
		build(l,mid,t<<1);
		build(mid+1,r,t<<1|1);
	}
	void upd(int l,int r,int p,int v,int t){
		if(l==r){
			if(v>0)s[l].insert(v);
			else s[l].erase(s[l].find(-v));
			mn[t]=s[l].empty()?MP(inf,0ll):MP(*s[l].begin(),l);
			return;
		}
		int mid=(l+r)>>1;
		if(mid>=p)upd(l,mid,p,v,t<<1);
		else upd(mid+1,r,p,v,t<<1|1);
		pushup(t);
	}
	pii qry(int l,int r,int L,int R,int t){
		if(L<=l&&r<=R)return mn[t];
		int mid=(l+r)>>1;
		if(mid>=L&&mid<R)return min(qry(l,mid,L,R,t<<1),qry(mid+1,r,L,R,t<<1|1));
		if(mid>=L)return qry(l,mid,L,R,t<<1);
		return qry(mid+1,r,L,R,t<<1|1);
	}
}sgt3;

bool Med;
signed main(){
	fprintf(stderr,"%.3lfMb\n",(&Mbe-&Med)/1024./1024.);
	n=read(),m=read();
	sgt1.build(1,n,1);
	sgt3.build(1,n,1);
	rep(i,1,m){
		scanf("%s",op);
		int x=read(),y=read();
		if(op[0]=='A'){
			if(sgt1.qry(1,n,x,n,1)){
				ans+=y;
				sgt1.upd(1,n,x,n,-1,1);
				sgt3.upd(1,n,x,y,1);
			}else{
				int R=sgt1.srhl(1,n,x,n,1).se;
				pii p=sgt3.qry(1,n,1,R,1);
				if(p.fi<y){
					assert(p.se);
					sgt1.upd(1,n,p.se,n,1,1);
					sgt2.upd(1,n,p.se,p.fi,1);
					sgt3.upd(1,n,p.se,-p.fi,1);
					ans+=y-p.fi;
					sgt1.upd(1,n,x,n,-1,1);
					sgt3.upd(1,n,x,y,1);
				}else{
					sgt2.upd(1,n,x,y,1);
				}
			}
		}else{
			multiset<int>&s=sgt2.s[x];
			if(s.find(y)!=s.end())sgt2.upd(1,n,x,-y,1);
			else{
				ans-=y;
				sgt3.upd(1,n,x,-y,1);
				sgt1.upd(1,n,x,n,1,1);
				int L=sgt1.srhr(1,n,1);
				pii p=sgt2.qry(1,n,L,n,1);
				if(p.se){
					ans+=p.fi;
					sgt1.upd(1,n,p.se,n,-1,1);
					sgt2.upd(1,n,p.se,-p.fi,1);
					sgt3.upd(1,n,p.se,p.fi,1);
				}
			}
		}
		printf("%lld\n",ans);
	}
	return 0;
}
```
