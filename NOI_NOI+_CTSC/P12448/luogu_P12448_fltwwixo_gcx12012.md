### 前言
和 @dadaaa 讨论了一晚上才意识到这是个简单题。
### Solution
这里给一个线段树二分的做法。

首先把 $\max$ 换成 $\min$，$+$ 换成 $-$，然后初始化把每个 $a_i$ 变成 $mx-a_i$，这里 $mx$ 是一个足够大的数。答案就是 $mx\times (n-k+1)$ 减去连续 1 段对答案的贡献和。

设 $f_{i,j}=[a_i\ge j]$，然后这就变成了一个维护连续 1 段的问题，假设当前查询的长度为 $k$，有一个长度为 $x$ 的段，那么这个段对答案的贡献为 $\max(0,x-k+1)$。

我们考虑用扫描线和并查集来维护初始的答案，并求出每个长度的段的个数，然后每次修改只会断掉一个连续段。这就相当于找到一个最长段 $[l,r]$ 使得其包含 $x$ 且该区间的最小值为 $a_x$，线段树二分维护即可。

时间复杂度是 $O(n\log n)$ 的，常数略大，但是能过。
```
#include<bits/stdc++.h>
#include<cmath>
#define ll long long
#define ld long double
#define ull unsigned long long
#define lll __int128
#define N 500010
#define For(i,a,b) for(int i=a;i<=b;++i)
#define Rof(i,a,b) for(int i=a;i>=b;--i)
#define ls x<<1
#define rs x<<1|1
#define lson ls,l,mid
#define rson rs,mid+1,r
#define mk make_pair
#define pb push_back
#define pii pair<int,int>
#define pque priority_queue
#define fi first
#define se second

using namespace std;
ll a[N],b[N];
ll n,q,mx1;

ll read(){
    ll x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
    return x*f;
}
ll cnt[N<<2],sum[N<<2];
void add(int x,int l,int r,int u,ll v){
	if(!u) return;
	if(l==r){
		cnt[x]+=v;
		sum[x]+=v*l;
		return;
	}
	int mid=(l+r)>>1;
	if(u<=mid) add(lson,u,v);
	else add(rson,u,v);
	cnt[x]=cnt[ls]+cnt[rs];
	sum[x]=sum[ls]+sum[rs];
}
ll qry(int x,int l,int r,int L,int R,int op){
	if(L<=l && r<=R) return op==1?cnt[x]:sum[x];
	int mid=(l+r)>>1;
	ll p=0;
	if(L<=mid) p+=qry(lson,L,R,op);
	if(R>mid) p+=qry(rson,L,R,op);
	return p;
}
int f[N],sz[N],lst[N],vis[N];
int gf(int x){
	if(f[x]==x) return x;
	return f[x]=gf(f[x]);
}
void add1(int x,ll now){
	vis[x]=1;
	if(!vis[x-1] && !vis[x+1]) lst[x]=now;
	else if(vis[x-1] && !vis[x+1]){
		add(1,1,n,sz[gf(x-1)],lst[gf(x-1)]-now);
		f[x]=gf(x-1);
		sz[gf(x-1)]+=sz[x];
		lst[gf(x-1)]=now;
	}else if(!vis[x-1] && vis[x+1]){
		add(1,1,n,sz[x+1],lst[x+1]-now);
		f[x+1]=x;
		sz[x]+=sz[x+1];
		lst[x]=now;
	}else{
		add(1,1,n,sz[gf(x-1)],lst[gf(x-1)]-now);
		add(1,1,n,sz[x+1],lst[x+1]-now);
		f[x]=f[x+1]=gf(x-1);
		sz[gf(x-1)]+=sz[x]+sz[x+1];
		lst[gf(x-1)]=now;
	}
}
int mx[N<<2];
void change(int x,int l,int r,int u,int v){
	if(l==r){
		mx[x]=v;
		return;
	}
	int mid=(l+r)>>1;
	if(u<=mid) change(lson,u,v);
	else change(rson,u,v);
	mx[x]=min(mx[ls],mx[rs]);
}
int ef1(int x,int l,int r,int p,ll val){
	if(r<=p && mx[x]>=val) return -1;
	if(l==r) return l;
	int mid=(l+r)>>1,pp=(mid<p?ef1(rson,p,val):-1);
	if(pp!=-1) return pp;
	pp=ef1(lson,p,val);
	return pp;
}
int ef2(int x,int l,int r,int p,ll val){
	if(l>=p && mx[x]>=val) return -1;
	if(l==r) return l;
	int mid=(l+r)>>1,pp=(p<=mid?ef2(lson,p,val):-1);
	if(pp!=-1) return pp;
	pp=ef2(rson,p,val);
	return pp;
}

int main()
{
    //freopen("gcx.in","r",stdin);
    //freopen("gcx.out","w",stdout);
    n=read(),q=read();
    For(i,1,n) a[i]=read(),mx1=max(mx1,a[i]+600000);
    For(i,1,n) a[i]=mx1-a[i],lst[i]=mx1,f[i]=b[i]=i,sz[i]=1;
    sort(b+1,b+n+1,[&](int x,int y){return a[x]>a[y];});
    For(i,1,n) add1(b[i],a[b[i]]);
    fill(vis+1,vis+n+1,0);
    For(i,1,n) if(!vis[gf(i)]) add(1,1,n,sz[gf(i)],lst[gf(i)]),vis[gf(i)]=1;
    //For(i,1,n) cout<<qry(1,1,n,i,i,1)<<' ';
    a[0]=a[n+1]=-2e8;
    For(i,0,n+1) change(1,0,n+1,i,a[i]);
    while(q--){
    	char c;
    	cin>>c;
    	ll x=read();
    	if(c=='?'){
    		ll ans=qry(1,1,n,x,n,2)-qry(1,1,n,x,n,1)*(x-1);
    		cout<<(n-x+1)*mx1-ans<<endl;
    	}else{
    		int l=ef1(1,0,n+1,x,a[x]),r=ef2(1,0,n+1,x,a[x]);
    		l++,r--;
    		//cout<<l<<' '<<r<<endl;
    		add(1,1,n,r-l+1,-1);
    		add(1,1,n,x-l,1);
    		add(1,1,n,r-x,1);
    		a[x]--;
    		change(1,0,n+1,x,a[x]);
    	}
    }
   	return 0;
}
/*

*/
```
