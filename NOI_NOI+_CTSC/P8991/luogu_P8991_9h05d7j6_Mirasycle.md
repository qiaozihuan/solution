利用前缀和转化，设前缀和序列为 $S$。那么对于一个 $S_r$，贪心来想其可能的 $S_{l-1}$ 必然是一个后缀 $\min$（不妨设 $S_r>S_{l-1}$）。于是我们放到单调栈里面求解，随机序列前缀和的后缀 $\min$ 个数大概是 $O(\sqrt n)$ 级别的，这样子可以大幅减少可能的状态数。

同时因为是随机情况，所以可以发现可能作为答案的区间长度必然不会太长，取阈值为 $B=2000$ 即可。以上两个优化可以将可能区间个数大幅降低。

然后就是一个单点加，矩阵求 $\max$ 了。可以扫描线 $+$ 树状数组解决。这样子在 $\sqrt n$ 的基础上带一个 $\log$。也可以分块求解，这样子 $O(1)$ 修改，$O(\sqrt n)$ 查询就实现了平衡。

两种写法我都实现了，下面是代码。你猜我这么懒的人为什么会写两种写法，其实是我先写了树状数组解法，TLE 了，以为是这个解法太慢了，于是改写了分块。后来才发现其实是因为那个约分操作可以在最后算答案的时候约分一次就行了，而我在中途约分了好多次导致常数巨大。

扫描线 $+$ 树状数组


```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define fi first
#define se second
#define mp make_pair
using namespace std;
typedef long long ll;
const int maxn=5e5+10;
struct Num{
	ll fm,fz;
	void upd(){
		if(!fm) return ;
		ll G=__gcd(fm,fz);
		fm/=G; fz/=G;
	}
	bool operator < (const Num& rhs) const { return fm*rhs.fz<rhs.fm*fz; }
}ans[maxn];
int n,m,a[maxn]; ll s[maxn]; int st[maxn],top=0;
vector<int> vec[maxn]; vector<pair<int,int> > q[maxn];
Num val(int l,int r){ return Num{(s[r]-s[l])*(s[r]-s[l]),r-l}; }
struct BIT{
	Num c[maxn];
	int lowbit(int x){ return x&-x; }
	void init(int n){ for(int i=1;i<=n+1;i++) c[i]=(Num){0,1}; }
	void modify(int x,Num v){ x++; for(;x;x-=lowbit(x)) c[x]=max(c[x],v); }
	Num query(int x){ Num res=(Num){0,1}; for(;x<=n+1;x+=lowbit(x)) res=max(res,c[x]); return res; }
}t;
int main(){
	ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
	cin>>n; t.init(n);
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++) s[i]=s[i-1]+a[i];
	st[top=1]=0; cin>>m; int L=2000; if(m==1) L=400;
	for(int i=1;i<=n;i++){
		while(top&&s[st[top]]>=s[i]) top--;
		for(int j=top;j>=1;j--){
			if(i-st[j]>L) break;
			vec[i].pb(st[j]);
		}
		st[++top]=i;
	}
	st[top=1]=0;
	for(int i=1;i<=n;i++){
		while(top&&s[st[top]]<=s[i]) top--;
		for(int j=top;j>=1;j--){
			if(i-st[j]>L) break;
			vec[i].pb(st[j]);
		}
		st[++top]=i;
	}
	for(int i=1;i<=m;i++){
		int l,r; cin>>l>>r;
		q[r].pb(l,i);
	}
	for(int i=1;i<=n;i++){
		for(auto z:vec[i]) t.modify(z,val(z,i)); 
		for(auto z:q[i]) ans[z.se]=t.query(z.fi);
	}
	for(int i=1;i<=m;i++){
		ans[i].upd();
		cout<<ans[i].fm<<" "<<ans[i].fz<<"\n";
	}
	return 0;
}
```

分块

```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define fi first
#define se second
#define mp make_pair
using namespace std;
typedef long long ll;
const int maxn=5e5+10;
const int maxB=510;
inline int read(){
	int x=0,f=1;char ch=getchar();
	while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}
	while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}
	return x*f;
}
struct Num{
	ll fm,fz;
	void upd(){
		if(!fm) return ;
		ll G=__gcd(fm,fz);
		fm/=G; fz/=G;
	}
	bool operator < (const Num& rhs) const { return fm*rhs.fz<rhs.fm*fz; }
}ans[maxn];
int n,m,a[maxn]; ll s[maxn]; int st[maxn],pos[maxn],top=0;
vector<int> vec[maxn]; vector<pair<int,int> > q[maxn];
Num val(int l,int r){ return Num{(s[r]-s[l])*(s[r]-s[l]),r-l}; }
struct block{
	Num mx,w[maxB]; int l,r;
	void init(int L,int R,int t){ 
		l=L; r=R; mx=(Num){0,1};
		for(int i=l;i<=r;i++) pos[i]=t,w[i-l+1]=(Num){0,1};
	}
	void modify(int x,Num val){
		x=x-l+1; w[x]=max(w[x],val);
		mx=max(mx,val);
	}
	Num query(int ql,int qr){
		if(ql==-1) ql=l;
		if(qr==-1) qr=r;
		ql=ql-l+1; qr=qr-l+1; Num res=(Num){0,1};
		for(int i=ql;i<=qr;i++) res=max(res,w[i]);
		return res;
	}
}b[maxB<<1];
Num Query(int l,int r){
	int p=pos[l],q=pos[r]; Num res={0,1};
	if(p==q) res=b[p].query(l,r); 
	else{
		res=max(res,b[p].query(l,-1));
		for(int i=p+1;i<=q-1;i++) res=max(res,b[i].mx);
		res=max(res,b[q].query(-1,r));
	}
	return res;
}
int main(){
//	ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) a[i]=read();
	for(int i=1;i<=n;i++) s[i]=s[i-1]+a[i];
	st[top=1]=0; cin>>m; int L=2000; if(m==1) L=400;
	for(int i=1;i<=n;i++){
		while(top&&s[st[top]]>=s[i]) top--;
		for(int j=top;j>=1;j--){
			if(i-st[j]>L) break;
			vec[i].pb(st[j]);
		}
		st[++top]=i;
	}
	st[top=1]=0;
	for(int i=1;i<=n;i++){
		while(top&&s[st[top]]<=s[i]) top--;
		for(int j=top;j>=1;j--){
			if(i-st[j]>L) break;
			vec[i].pb(st[j]);
		}
		st[++top]=i;
	}
	for(int i=1;i<=m;i++){
		int l,r; l=read(); r=read();
		q[r].pb(l,i);
	}
	int B=min(500,(int)sqrt(n)),cnt=n/B;
	for(int i=1;i<=cnt;i++) b[i].init((i-1)*B+1,i*B,i);
	if(B*cnt<n){ b[cnt+1].init(B*B+1,n,cnt+1); cnt++; }
	for(int i=1;i<=n;i++){
		for(auto z:vec[i]) b[pos[z+1]].modify(z+1,val(z,i));
		for(auto z:q[i]) ans[z.se]=Query(z.fi,i);
	}
	for(int i=1;i<=m;i++){
		ans[i].upd();
		cout<<ans[i].fm<<" "<<ans[i].fz<<"\n";
	}
	return 0;
}
```
