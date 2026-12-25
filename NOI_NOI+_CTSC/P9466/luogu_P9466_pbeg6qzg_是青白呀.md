原问题等价于构造一张图，使得汽车子图上 $i,j$ 在最大生成树上的最小边权为 $C_{i,j}$，自行车子图上 $i,j$ 在最小大生成树上的最小边权为 $B_{i,j}$。

考察只有一个 $B$ 限制的情况：我们从大到小枚举每个 $B$，若当前的 $i,j$ 未连通，则一定需要加边 $(i,j,B_{i,j})$；若已经加边则跳过，因为再加边显然无效。最后对于每个 pair，check 是否合法即可，可以直接使用 Floyd 求两个点路径上最小边的最大值。不难发现，若不合法，则一定不存在合法方案。

对于 $C$ 限制，我们仍然可以考虑上述过程。不妨考察 $A_{i,j}=W-B_{i,j}$。注意到我们在修建了一条 $B_{i,j}$ 的自行车道之后，一定会附带一条 $A_{i,j}$ 的汽车道。若 $A_{i,j}\leq C_{i,j}$，则不对整个流程产生影响，因为合法情况下一定会存在 $i\to j$ 的 $C$ 更大的路径，故 $A$ 的边一定可以不出现在最大生成树上；否则会导致 $C$ 的限制不能被满足。因此在建立 $B$ 限制的最大生成树时，碰到 $A>C$ 的边，需要跳过。不难发现此时仍然是不存在更优操作方案的。$C$ 上产生的限制同理。

因此直接按照上述方式分别建立 $B$ 和 $C$ 的最大生成树并进行拼合即可。由于对方边不会对该种边的答案产生影响，因此最后通过 Floyd 对两棵树分别进行 check 即可，无需考虑对方树带来的额外边。复杂度 $O(n^3)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define mp make_pair
#define sec second
#define fir first
#define pii pair<int,int>
#define lowbit(i) i&-i
#define int long long
#define double long double
#define qingbai 666
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
const int N=505,M=5e5+5,S=(1<<15)+5,inf=(ll)1e18+7,mo=1e9+7;
const double eps=1e-8;
void read(int &p){
	int x=0,w=1;
	char ch=0;
	while(!isdigit(ch)){
		if(ch=='-')w=-1;
		ch=getchar();
	}
	while(isdigit(ch)){
		x=(x<<1)+(x<<3)+ch-'0';
		ch=getchar();
	}
	p=x*w;
}
int n,w,b[N][N],c[N][N],cntb,cntc;
struct edge{
    int x,y,v;
    friend bool operator<(edge x,edge y){
        return x.v>y.v;
    }
}eb[N*N],ec[N*N];
vector<edge>ans;
int valb[N][N],valc[N][N];
struct bcj{
    int fa[N];
    void init(){
        rep(i,1,n)
            fa[i]=i;
    }
    int find(int x){
        if(fa[x]==x)return x;
        return fa[x]=find(fa[x]);
    }
    bool merge(int x,int y){
        x=find(x),y=find(y);
        if(x==y)return 0;
        fa[x]=y;
        return 1;
    }
}B;
signed main(){
    read(n),read(w);
    rep(j,2,n){
        rep(i,1,j-1)
            read(c[i][j]),ec[++cntc]=(edge){i,j,c[i][j]};
    }
    rep(j,2,n){
        rep(i,1,j-1)
            read(b[i][j]),eb[++cntb]=(edge){i,j,b[i][j]};
    }
    sort(eb+1,eb+cntb+1),sort(ec+1,ec+cntc+1);
    rep(i,1,n){
        rep(j,1,n)
            valb[i][j]=valc[i][j]=(i==j?0:-inf);
    }
    B.init();
    rep(i,1,cntb){
        int x=eb[i].x,y=eb[i].y,v=eb[i].v;
        if(c[x][y]+v<w)continue;
        if(B.merge(x,y))ans.push_back((edge){x,y,v}),valb[x][y]=valb[y][x]=v;
    }
    B.init();
    rep(i,1,cntc){
        int x=ec[i].x,y=ec[i].y,v=ec[i].v;
        if(b[x][y]+v<w)continue;
        if(B.merge(x,y))ans.push_back((edge){x,y,w-v}),valc[x][y]=valc[y][x]=v;
    }
    rep(k,1,n){
        rep(i,1,n){
            rep(j,1,n){
                valb[i][j]=max(valb[i][j],min(valb[i][k],valb[k][j]));
                valc[i][j]=max(valc[i][j],min(valc[i][k],valc[k][j]));
            }
        }
    }
    bool ok=1;
    rep(i,1,n){
        rep(j,i+1,n)
            if(valb[i][j]!=b[i][j]||valc[i][j]!=c[i][j])ok=0;
    }
    if(!ok)puts("NO");
    else{
        printf("%lld\n",ans.size());
        for(auto j:ans)
            printf("%lld %lld %lld\n",j.x-1,j.y-1,j.v);
    }
    return 0;
}
```
