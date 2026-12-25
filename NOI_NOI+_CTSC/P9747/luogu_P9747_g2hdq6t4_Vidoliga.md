好题。

首先原序列是**好的**条件是难以快速判断的，那么首先该做的第一件事就是序列是**好的**的**充要**条件。

直接找充要条件显然不现实，考虑手玩**多个**必要条件，然后考虑能否拼出一个充要的。

接下来我将说明哪些条件是充要的。

我们称**超集数**为满足在这个序列上，其二进制或这个序列上任意数仍然是其本身。

1. 好的序列中必须包含至少一个**超集数**

容易发现的是，如果希望一个序列最终变成一个数，那个数显然是所有数的二进制或，而覆盖操作必须要在原序列存在才能使得最终变成一个数，固必然存在一个**超集数**。

2. 一个序列拥有两个**超集数**，则这个序列是好的，否则若经过若干次操作仍然无法使得原序列拥有两个**超集数**，则该序列不是好的

首先可以发现，若两个超集数相邻，那么通过往左右两边覆盖一定可以使得序列变成全部都是**超集数**，若两个**超集数**不相邻，设在序列上两个**超集数**分别在 $x,y$，由于 $[x,y-1]$ 和 $[x+1,y]$ 的二进制或相等（都有**超集数**），那么使用 $[x,y-1]$ 覆盖 $[x+1,y]$ 可以使得两个**超集数**落在 $x,x+1$ 上，从而相邻。

那么如果一个序列无论如何也无法得到两个**超集数**，那么考虑一个序列最终被覆盖成全部相等前的操作，一定是用一个全部相等的序列去覆盖另一个序列（否则最终序列一定不是全部相等），而又由于之前理论，最后全部数都是**超集数**，那么又由于这个序列无论怎么操作都无法得出两个**超集数**，那么这个序列一定无法全部覆盖成一个数。

3. 一个序列无论怎么操作，都无法得到两个**超集数**当且仅当，唯一那个**超集数**，左边所有数二进制或不等于这个**超集数**，右边所有数二进制或不等于这个**超集数**

观察一次操作是什么情况，我将超集数以及其左（右）边的一段向右（左）覆盖，右（左）边的二进制或不增，左（右）边的二进制或不变，想要通过一次操作使得序列有两个**超集数**必须满足的是选择的两个区间不交，一个包含超集数，另一个没有（否则原本拥有的**超集数**会被另一个区间覆盖），那么就不难发现上述条件满足。

那么这个**好的**序列的充要条件就可以简单描述了，现在问题是快速求解。

考虑一个数 $a_i$ 作为**超集数**，对所有查询的贡献。

首先可以求出 $L_{1,i},R_{1,i},L_{2,i},R_{2,i}$ 分别表示 $[L_{1,i},i]$ 二进制或为 $a_{i}$ 而 $[L_{1,i}-1,i]$ 二进制或不为 $a_{i}$，$[R_{1,i},i-1]$ 二进制或为 $a_{i}$ 而 $[R_{1,i}+1,i-1]$ 二进制或不为 $a_{i}$，$[i+1,L_{2,i}]$ 二进制或为 $a_{i}$ 而 $[i+1,L_{2,i}-1]$ 二进制或不为 $a_{i}$，$[i,R_{2,i}]$ 二进制或为 $a_{i}$ 而 $[i,R_{1,i}+1]$ 二进制或不为 $a_{i}$。

那么对于原序列为 $a[l:r]$，$a_i$ 作为**超集数**的充要条件又可以形式得描述为：

$L_{1,i}\leq l \leq R_{1,i}\ \text{or}\ L_{2,i}\leq r \leq R_{2,i}$


那么求一个区间的最长合法子区间就形如一个二位数点，稍加分讨即可。

复杂度 $O(n \log n)$。

```cpp
#pragma GCC target("sse,sse2,sse3,ssse3,sse4,popcnt,abm,mmx,avx,avx2")
#include<bits/stdc++.h>
#define ll long long
#define pii pair<int,int>
#define MP make_pair
#define fi first
#define se second
#define pb push_back
//#define int ll
using namespace std;
const int N=2e6+20,M=1e6+20,mod=998244353,LGN=22;
int n,q;
struct Bit1{
	int s[N];
	inline int lb(int x){return x&(-x);}
	inline void upd(int x,int v){for(;x<=n;x+=lb(x)) s[x]+=v;}
	inline void upd(int l,int r,int v){upd(l,v),upd(r+1,-v);}
	inline int qry(int x){int res=0;for(;x;x-=lb(x)) res+=s[x];return res;}
}t;
struct Bit2{
	int s[N];
	inline int lb(int x){return x&(-x);}
	inline void upd(int x,int v){while(x) s[x]=max(s[x],v),x-=lb(x);}
	inline int qry(int x){int res=0;for(;x<=n;x+=lb(x)) res=max(res,s[x]);return res;} 
}tr;
struct Seg2{
	int s[N<<2];
	inline void init(){for(int i=0;i<n<<2;i++) s[i]=0;}
	void upd(int rt,int l,int r,int ql,int qr,int v){
		if(ql<=l&&r<=qr) return s[rt]=max(s[rt],v),void();
		int mid=(l+r)>>1;
		if(ql<=mid) upd(rt<<1,l,mid,ql,qr,v);
		if(qr>mid) upd(rt<<1|1,mid+1,r,ql,qr,v);
	}
	int qry(int rt,int l,int r,int p){
		if(l==r) return s[rt];
		int mid=(l+r)>>1;
		if(p<=mid) return max(s[rt],qry(rt<<1,l,mid,p));
		else return max(s[rt],qry(rt<<1|1,mid+1,r,p));
	}
}s;
int a[N],L1[N],R1[N],L2[N],R2[N],st[N][LGN],lg[N],ans[N];
inline int qry(int l,int r){
	int k=lg[r-l+1];
	return st[l][k]|st[r-(1<<k)+1][k];
}
struct Node{int l,r;bool fl;};
vector<pii> vec[N],vc[N];vector<int> v[N];vector<Node> ve[N],e[N],v1[N],v2[N];
bool fl1[N],fl2[N];
void solve(){
	cin>>n>>q;
	for(int i=1;i<=n;i++) cin>>a[i],st[i][0]=a[i];
	int res=0;
	for(int j=1;j<LGN;j++){
		for(int i=1;i+(1<<j)-1<=n;i++) st[i][j]=st[i][j-1]|st[i+(1<<j-1)][j-1];
	}
	for(int i=1;i<=n;i++) fl1[i]=fl2[i]=1;
	for(int i=1,l,r,res;i<=n;i++){
		l=1,r=i,res=i;
		while(l<=r){
			int mid=(l+r)>>1;
			if(qry(mid,i)==a[i]) r=mid-1,res=mid; 
			else l=mid+1;
		}
		L1[i]=res;
		if(L1[i]==i||qry(L1[i],i-1)!=a[i]) fl1[i]=0;
		l=i,r=n,res=i;
		while(l<=r){
			int mid=(l+r)>>1;
			if(qry(i,mid)==a[i]) l=mid+1,res=mid; 
			else r=mid-1;
		}
		R2[i]=res;
		if(R2[i]==i||qry(i+1,R2[i])!=a[i]) fl2[i]=0;
		l=L1[i],r=i-1,res=L1[i];
		while(l<=r){
			int mid=(l+r)>>1;
			if(qry(mid,i-1)==a[i]) l=mid+1,res=mid;
			else r=mid-1;
		}R1[i]=res;
		l=i+1,r=R2[i],res=R2[i];
		while(l<=r){
			int mid=(l+r)>>1;
			if(qry(i+1,mid)==a[i]) r=mid-1,res=mid;
			else l=mid+1;
		}L2[i]=res;
	}
	for(int i=1;i<=q;i++) ans[i]=1;
	for(int i=1;i<=n;i++) if(fl1[i]||fl2[i]) v[R2[i]].pb(L1[i]);
	for(int i=1;i<=n;i++){
		if(fl1[i]) v1[R2[i]].pb((Node){L1[i],R1[i],0}),v1[i-1].pb((Node){L1[i],R1[i],1});
		if(fl2[i]) v2[L1[i]].pb((Node){L2[i],R2[i],0}),v2[i+1].pb((Node){L2[i],R2[i],1});
		if(fl2[i]) ve[R2[i]].pb((Node){L1[i],i,1});
		if(fl1[i]) ve[R2[i]].pb((Node){L1[i],R1[i],1});
		if(fl1[i]) e[L1[i]].pb((Node){i,R2[i],0});
		if(fl2[i]) e[L1[i]].pb((Node){L2[i],R2[i],0});
	}
	for(int i=1,l,r;i<=q;i++) cin>>l>>r,vec[r].pb(MP(l,i)),vc[l].pb(MP(r,i));
	for(int i=1;i<=n;i++){
		for(int u:v[i]) tr.upd(u,i-u+1);
		for(auto u:vec[i]) ans[u.se]=max(ans[u.se],tr.qry(u.fi));
	}
	for(int i=1;i<=n;i++){
		for(Node u:ve[i]) s.upd(1,1,n,u.l,u.r,i);
		for(auto u:vec[i]) ans[u.se]=max(ans[u.se],s.qry(1,1,n,u.fi)-u.fi+1);
	}s.init();
	for(int i=n;i;i--){
		for(Node u:e[i]) s.upd(1,1,n,u.l,u.r,n-i+1);
		for(auto u:vc[i]){
			int p=s.qry(1,1,n,u.fi);
			if(p) ans[u.se]=max(ans[u.se],u.fi-(n-p+1)+1);
		}
	}s.init();
	for(int i=1;i<=n;i++){
		for(Node u:v2[i]){
			if(!u.fl) t.upd(u.l,u.r,1);
			else t.upd(u.l,u.r,-1);
		}
		for(auto u:vc[i]) if(t.qry(u.fi)) ans[u.se]=max(ans[u.se],u.fi-i+1);
	}
	for(int i=1;i<=n;i++) t.s[i]=0;
	for(int i=n;i;i--){
		for(Node u:v1[i]){
			if(!u.fl) t.upd(u.l,u.r,1);
			else t.upd(u.l,u.r,-1);
		}
		for(auto u:vec[i]) if(t.qry(u.fi)) ans[u.se]=max(ans[u.se],i-u.fi+1);
	}
	for(int i=1;i<=n;i++) t.s[i]=0;
	for(int i=1;i<=q;i++) cout<<ans[i]<<'\n';
	for(int i=1;i<=n;i++) tr.s[i]=0,vector<pii>().swap(vc[i]),vector<pii>().swap(vec[i]),vector<Node>().swap(v1[i]),vector<Node>().swap(v2[i]);
	for(int i=1;i<=n;i++) vector<Node>().swap(ve[i]),vector<Node>().swap(e[i]),vector<int>().swap(v[i]);
}
signed main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	lg[0]=-1;for(int i=1;i<N;i++) lg[i]=lg[i>>1]+1;
	int T,id;cin>>T>>id;
	while(T--) solve();
	return 0;
}
```
