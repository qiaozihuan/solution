记 $F_i,G_i$ 分别表示值 $i$ 第一次和最后一次出现的位置，则本质不同逆序对数为满足 $i<j,G_i>F_j$ 的二元组 $(i,j)$ 的数量。

于是不带修改的情况直接用 `set` 维护 $F,G$ 数组作二维偏序，带修改相当于加入了时间维，作三维偏序即可。具体地， 对于一个四元组 $(F_i,i,t,coef)$，其对时间 $t$ 的贡献为 $coef$ 乘上所有满足 $G_j>F_i,j<i,t'\leq t$ 的四元组 $(G_j,j,t',coef')$ 的 $coef'$ 之和。对于四元组 $(G_i,i,t,coef)$ 同理。

注意枚举顺序和重复计数等细节即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define i64 long long
#define i128 __int128 
#define ull unsigned long long
#define pii pair<int,int>
#define pll pair<long long,long long>
#define fir first
#define INF (1e9) 
#define sec second
#define pb push_back
#define eb emplace_back

const int N=1e5+9,M=1e6+9;
const int MOD=1e9+7,base=251;
const double eps=1e-14;
inline void chkmax(int &x,int y){x=x<y?y:x;}
inline void chkmin(int &x,int y){x=x<y?x:y;}
inline void chkmax(i64 &x,i64 y){x=x<y?y:x;}
inline void chkmin(i64 &x,i64 y){x=x<y?x:y;}
inline int lowbit(int x){return x&(-x);}
int qpow(int a,int b,int p){
    int ret=1;
    while(b){
        if(b&1) ret=1ll*ret*a%p;
        a=1ll*a*a%p;
        b>>=1;
    }
    return ret; 
}

int n,m,a[N],tot,lt;
i64 ans[N];
struct BIT{
	int f[N];
	void modify(int u,int val){
		for(;u<=m+1;u+=lowbit(u))
			f[u]+=val; 
	} 
	int query(int u){ 
		int ret=0;
		for(;u;u-=lowbit(u))
			ret+=f[u];
		return ret;
	}
	int query(int L,int R){
		if(L>R) return 0;
		return query(R)-query(L-1);
	}
} T;
int F[N],G[N]; 
set<int> s[N]; 
struct node{
	int op,x,y,z,coef;
} q[M],tmp[M];
bool cmp1(node u,node v){
	return u.x!=v.x?u.x<v.x:u.op<v.op;
}
bool cmp2(node u,node v){
	return u.y!=v.y?u.y<v.y:u.op<v.op;
}
void cdq(int l,int r){
	if(l==r) return ;
	int mid=l+r>>1;
	cdq(l,mid); cdq(mid+1,r);
	
	for(int i=r,j=mid;i>=mid+1;--i){
		while(j>=l && q[j].y>q[i].y){
			if(q[j].op) T.modify(q[j].z,q[j].coef);
			--j;
		}
		if(!q[i].op) ans[q[i].z]+=q[i].coef*T.query(q[i].z);
	} 
	for(int i=r,j=mid;i>=mid+1;--i){
		while(j>=l && q[j].y>q[i].y){
			if(q[j].op) T.modify(q[j].z,-q[j].coef);
			--j;
		}
	} 
	for(int i=l,j=mid+1;i<=mid;++i){
		while(j<=r && q[j].y<q[i].y){
			if(!q[j].op) T.modify(q[j].z,q[j].coef);
			++j;
		}
		if(q[i].op) ans[q[i].z]+=q[i].coef*T.query(q[i].z);
	}
	for(int i=l,j=mid+1;i<=mid;++i){
		while(j<=r && q[j].y<q[i].y){
			if(!q[j].op) T.modify(q[j].z,-q[j].coef);
			++j;
		}
	}
	
	int i=l,j=mid+1,k=l-1;
	while(i<=mid && j<=r){
		if(cmp2(q[i],q[j])) tmp[++k]=q[i++];
		else tmp[++k]=q[j++];
	} 
	while(i<=mid) tmp[++k]=q[i++];
	while(j<=r) tmp[++k]=q[j++];
	for(int o=l;o<=r;++o) q[o]=tmp[o];
}
void upd(int col,int t){
	int L,R;
	if(s[col].empty()) L=n+1,R=0;
	else L=*s[col].begin(),R=*s[col].rbegin();
	if(L!=F[col]){
		q[++tot]={0,col,F[col],t,-1};
		q[++tot]={0,col,F[col]=L,t,1};
	}
	if(R!=G[col]){
		q[++tot]={1,col,G[col],t,-1};
		q[++tot]={1,col,G[col]=R,t,1};
	}
}
void Mian(){
	cin>>n;
	for(int i=1;i<=n;++i){
		cin>>a[i];
		s[a[i]].insert(i); 
	}
	for(int i=1;i<=n;++i){
		if(s[i].empty()) F[i]=n+1,G[i]=0;
		else F[i]=*s[i].begin(),G[i]=*s[i].rbegin();
		q[++tot]={0,i,F[i],1,1};
		q[++tot]={1,i,G[i],1,1};
	}
	cin>>m;
	for(int i=1;i<=m;++i){
		int x,y; cin>>x>>y;
		s[a[x]].erase(x);
		upd(a[x],i+1);
		s[y].insert(x); a[x]=y;
		upd(y,i+1);
	}
	sort(q+1,q+tot+1,cmp1);
	cdq(1,tot);
	for(int i=1;i<=m+1;++i){
		if(i>1) ans[i]+=ans[i-1];
		else ans[i]/=2;
		cout<<ans[i]<<'\n';
	}
}
void Mianclr(){
	
} 
signed main(){
    ios::sync_with_stdio(false); 
    cin.tie(0); cout.tie(0);     
	
	//freopen("ftc1.in","r",stdin);
	//freopen("r.out","w",stdout);
	
    int c,T=1; //cin>>T;
    while(T--){
    	Mian();
		Mianclr();
	}
}

```
