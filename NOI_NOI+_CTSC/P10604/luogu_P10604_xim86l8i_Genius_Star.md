### 思路：

注意到是求每个点到其它所有点距离的第 $k$ 小，考虑换根。

先预处理出所有点到 $1$ 的距离 $dis$，当从 $u$ 换到 $v$ 且边权为 $w$ 时：

- 对于所有在 $v$ 子树内的点 $i$，令 $dis_i \gets dis_i -w$。

- 对于所有不在 $v$ 子树的点 $j$，令 $dis_j \gets dis_j + w$；可以转化为先全局加，再子树减。

- 即可以对于所有在 $v$ 子树内的点 $i$，令 $dis_i \gets dis_i -2w$，然后全局加标记 $Tag \gets Tag + w$。

现在问题可以转化为区间加减，全局求第 $k$ 小，这不就[由乃打扑克](https://www.luogu.com.cn/problem/P5356)的弱化吗！！！

于是直接分块，然后二分答案，对于每个块二分求贡献。

时间复杂度为 $O(N \sqrt{N} \log^2 N)$。

当然，你也可以写 $O(N \log^3 N)$ 的点分树。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define Add(x,y) (x+y>=mod)?(x+y-mod):(x+y)
#define lowbit(x) x&(-x)
#define full(l,r,x) for(auto it=l;it!=r;it++) (*it)=x
#define Full(a) memset(a,0,sizeof(a))
#define open(s1,s2) freopen(s1,"r",stdin),freopen(s2,"w",stdout);
using namespace std;
typedef double db;
typedef long long ll;
const ll N=15005,M=sqrt(N)+10;
inline ll read(){ 
    ll x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')
          f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=(x<<1)+(x<<3)+(c^48);
        c=getchar();
    }
    return x*f;
}
inline void write(ll x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)
	  write(x/10);
	putchar(x%10+'0');
}
ll n,k,cnt,Tag;
ll A[N],a[N],b[N],dfn[N],ans[N],siz[N];
ll L[M],R[M],T[M],H[M],Max[M],Min[M];
ll V[M][M];
vector<pair<ll,ll>> E[N];
void add(ll u,ll v,ll w){
	E[u].push_back({v,w});
	E[v].push_back({u,w});
}
void dfs1(ll u,ll fa){
	siz[u]=1;
	dfn[u]=++cnt;
	for(auto t:E[u]){
		ll v=t.first,w=t.second;
		if(v==fa)
		  continue;
		b[v]=b[u]+w;
		dfs1(v,u);
		siz[u]+=siz[v];
	}
}
void init(ll i){
	H[i]=0;
	ll l=L[i],r=R[i];
	for(int x=l;x<=r;x++)
	  V[i][++H[i]]=a[x];
	sort(V[i]+1,V[i]+H[i]+1);
	Max[i]=V[i][H[i]];
	Min[i]=V[i][1];
}
void init(){
	for(int i=1;i<=n;i++)
	  a[dfn[i]]=b[i];
	ll k=sqrt(n),t=n/k;
	if(n%k!=0)
	  t++;
	for(int i=1;i<=t;i++){
		L[i]=(i-1)*k+1;
		R[i]=i*k;
	} 
	R[t]=n;
	for(int i=1;i<=n;i++)
	  A[i]=(i-1)/k+1;
	for(int i=1;i<=t;i++)
	  init(i);
}
void update(ll x,ll y,ll v){
	ll l=A[x],r=A[y];
	if(l==r){
		for(int i=x;i<=y;i++)
		  a[i]+=v;
		init(l);
	}
	else{
		for(int i=x;i<=R[l];i++)
		  a[i]+=v;
		for(int i=L[r];i<=y;i++)
		  a[i]+=v;
		init(l),init(r);
		for(int i=l+1;i<=r-1;i++)
		  T[i]+=v;
	}
}
ll check(ll x,ll y,ll v){
	ll l=A[x],r=A[y],ans=0;
	if(l==r){
		for(int i=x;i<=y;i++)
		  if(a[i]+T[l]<=v)
		    ans++;		
	}
	else{
		for(int i=x;i<=R[l];i++)
		  if(a[i]+T[l]<=v)
		    ans++;	
		for(int i=L[r];i<=y;i++)
		  if(a[i]+T[r]<=v)
		    ans++;
		for(int i=l+1;i<=r-1;i++){
			if(Min[i]+T[i]>v)
			  continue;
			if(Max[i]+T[i]<=v){
				ans+=R[i]-L[i]+1;
				continue;
			}
			ll l=1,r=H[i];
			while(l<r){
				ll mid=(l+r+1)>>1;
				if(V[i][mid]+T[i]<=v)
				  l=mid;
				else 
				  r=mid-1;	
			}
			if(V[i][l]+T[i]<=v)
			  ans+=l;
		}	
	}
	return ans;
}
ll qureyMin(ll x,ll y){
	ll l=A[x],r=A[y],ans=1e15;
	if(l==r){
		for(int i=x;i<=y;i++)
		  ans=min(ans,a[i]+T[l]);
	}
	else{
		for(int i=x;i<=R[l];i++)
		  ans=min(ans,a[i]+T[l]);
		for(int i=L[r];i<=y;i++)
		  ans=min(ans,a[i]+T[r]);
		for(int i=l+1;i<=r-1;i++)
		  ans=min(ans,Min[i]+T[i]);
	}
	return ans;
}
ll qureyMax(ll x,ll y){
	ll l=A[x],r=A[y],ans=-1e15;
	if(l==r){
		for(int i=x;i<=y;i++)
		  ans=max(ans,a[i]+T[l]);
	}
	else{
		for(int i=x;i<=R[l];i++)
		  ans=max(ans,a[i]+T[l]);
		for(int i=L[r];i<=y;i++)
		  ans=max(ans,a[i]+T[r]);
		for(int i=l+1;i<=r-1;i++)
		  ans=max(ans,Max[i]+T[i]);
	}
	return ans;
}
ll solve(ll a,ll b,ll k){
	if(k<1||k>b-a+1) 
	  return -1;
	ll l=qureyMin(a,b),r=qureyMax(a,b),ans=-1;
	while(l<=r){
		ll mid=(l+r)>>1;
		if(check(a,b,mid)<k)
		  l=mid+1;
		else{
			r=mid-1;
			ans=mid;
		}
	}
	return ans;
}
void dfs2(ll u,ll fa){
	ans[u]=solve(1,n,k+1)+Tag;
	for(auto t:E[u]){
		ll v=t.first,w=t.second;
		if(v==fa)
		  continue;
		Tag+=w;
		update(dfn[v],dfn[v]+siz[v]-1,-2ll*w);
		dfs2(v,u);
		Tag-=w;
		update(dfn[v],dfn[v]+siz[v]-1,2ll*w);
	}
}
int main(){
	n=read(),k=read();
	for(int u,v,w,i=1;i<n;i++){
		u=read(),v=read(),w=read();
		add(u,v,w);
	}
	dfs1(1,0);
	init();
	dfs2(1,0);
	for(int i=1;i<=n;i++){
		write(ans[i]);
		putchar('\n');
	}
	return 0;
}
```
