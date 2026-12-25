考虑如何刻画一个设施同时用了火电和太阳能电这个条件。

可以建立一个正图，一个反图。让正图中所有与 $S$ 相连的发电厂都用火电，反图中与 $T$ 相连的发电厂都用太阳能，这样如果一个设施 $u$ 即用火电又用太阳能，那么必然存在形如 $S\rightsquigarrow u\rightsquigarrow T$ 的这样一个路径，所以可以连边 $u\rightarrow u+n$，边权为 $a_i$，此时这条边一定会被割掉。这就表示了 $u$ 如果是混合电将付出 $a_i$ 的代价。这也是本题最巧妙的一步。

接下来就简单了，对于所有火电发电厂 $k$，我们让 $S\rightarrow u$，边权为 $a_u+X$；$u+n \rightarrow T$，边权为 $X$，其中 $X$ 是一个较大的数，这是为了保证两条边不会同时割，否则解将不合法。对于太阳能发电厂同理建图。

图之间的边权设为 $\infty$，直接跑最小割就是答案，别忘了要减去发电厂数量乘上 $X$ 的值。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define pii pair<int,int>
#define pll pair<long long,long long>
#define i28 __int128 
#define fir first
#define INF (1e9) 
#define sec second
#define pb push_back
#define eb emplace_back

const int N=5000+9,M=1e5+9;
const int MOD=1e9+7,base=251;
const double eps=1e-14;
inline void chkmax(int &x,int y){x=x<y?y:x;}
inline void chkmin(int &x,int y){x=x<y?x:y;}
inline void chkmax(ll &x,ll y){x=x<y?y:x;}
inline void chkmin(ll &x,ll y){x=x<y?x:y;}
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

struct Dinic{
    #define MAXN 200000+9
    #define MAXM 500000+9

    int n,s,t;
    int head[MAXN],tot=1;
    //remember to reset the tot
    int nxt[MAXM],to[MAXM],w[MAXM];
    void add2(int u,int v,int x){
        nxt[++tot]=head[u];
        head[u]=tot;
        to[tot]=v;
        w[tot]=x;
    }
    void add(int u,int v,int x){
        add2(u,v,x);
        add2(v,u,0);
    }
    int dep[MAXN],cur[MAXN];
    queue<int> q;
    bool bfs(){
        for(int i=1;i<=n;++i) dep[i]=0;
        for(int i=1;i<=n;++i) cur[i]=head[i];
        // 1-index
        dep[s]=1; q.push(s);
        while(!q.empty()){
            int u=q.front(); q.pop();
            for(int i=head[u];i;i=nxt[i]){
                if(!dep[to[i]] && w[i]){
                    dep[to[i]]=dep[u]+1;
                    q.push(to[i]);
                }
            }
        }
        return dep[t];
    }
    int dfs(int u,int flow){
        if(u==t) return flow;
        int out=0;
        for(int i=cur[u];i && flow;i=nxt[i]){
            cur[u]=i;
            if(w[i] && dep[to[i]]==dep[u]+1){
                int x=dfs(to[i],min(flow,w[i]));
                flow-=x; out+=x;
                w[i]-=x; w[i^1]+=x;
            }
        }
        return out;
    }
    int solve(){
        int ans=0;
        while(bfs())
            ans+=dfs(s,INF);
        return ans;
    }
} G;
int n,m,a[N],d[N],bn=(int)(1e6),sum; 
void Mian(){
	cin>>n>>m;
	for(int i=1;i<=n;++i) cin>>d[i];
	for(int i=1;i<=n;++i) cin>>a[i];
	
	G.n=n*2+2;
	G.s=n*2+1; G.t=n*2+2;
	for(int i=1;i<=m;++i){
		int u,v; cin>>u>>v;
		G.add(u,v,INF);
		G.add(v+n,u+n,INF);
	}
	for(int i=1;i<=n;++i){
		if(d[i]==-1) G.add(i,i+n,a[i]); 
		if(d[i]==0){
			G.add(G.s,i,bn+a[i]);
			G.add(i+n,G.t,bn);
			G.add(i,i+n,INF);
			++sum;
		}
		if(d[i]==1){
			G.add(G.s,i,bn);
			G.add(i+n,G.t,bn+a[i]);
			G.add(i,i+n,INF);
			++sum;
		}
	} 
	cout<<G.solve()-sum*bn;
}
void Mianclr(){
	
} 
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
	
	//freopen("P10544_3.in","r",stdin);
	//freopen("P10544_3.op","w",stdout);
	
    int c,T=1; //cin>>T;
    while(T--){
    	Mian();
		Mianclr(); 
	}
}


```
