考虑要表示 $[0,10^9]$ 只需要表示出 $[0,2^{30})$。于是考虑用一条路径表示 $x\times 2^k(x\in[0,2^6))$，这样就可以用五条路径拼起来。

考虑每一部分（以 $[0,2^6)$ 为例）么表示：容易想到枚举 $x(1\le x \le 7)$ 和 $x\times 2^3(1\le x\le 7)$。在这两部分各选一个点（或者不选）就可以表示出这一部分的所有数，类似于：

![](https://cdn.luogu.com.cn/upload/image_hosting/ubkkcdv3.png)

那么这样就需要 $5\times 15=75$ 个点。考虑到中间那个点五个部分可以共用，于是优化到 $5\times 14+1=71$ 个点。

为了方便接下来的说明，我们约定：

- 上图中上面一排的点称为“上部点”；其中点 $2$ 是第一个下部点，以此类推。
- 上图中下面一排的点称为“下部点”；其中点 $9$ 是第一个下部点，以此类推。
- 上图中点 $1$ 称为“中心点”，特别地，第 $0$ 个上部点和下部点也是它。

再考虑一个事情：注意到可以在上图中找到 $8 \rightarrow 1 \rightarrow 15$ 这一条路径，它的权值为 $64$，正好对应下一块的表示 $1$ 的边，于是：将第 $i(i>1)$ 部分的中间点替换为**第 $i-1$ 部分的第 $x$ 个下部点**，将表示 $1$ 的边的端点替换为**第 $i-1$ 部分第 $8-x$ 个下部点**。那么这样就无需构造表示 $1$ 的边，这样就可以做到 $5\times 13+2=67$ 个点。

注意到上述构造方法中第 $i$ 个部分中每一个下部点都只负责表示 $8$ 个值，如果可以通过某种方式不使用这个下部点也可以构造这 $8$ 个值，那么就可以删去这个下部点。

于是在经过一些尝试后，我们在第 $1$ 和第 $3$ 个部分删除第 $2$ 个下部点，并在上述替换方案中取。删去之后只需要考虑需要使用第 $2$ 个下部点的情况如何构造即可，具体构造方法如下：假设目前正在考虑第 $i$ 个部分，且它需要第 $v_1$ 个上部点，第 $2$ 个下部点（删去第 $2$ 个下部点后不重新编号），对第 $i+1$ 个部分的情况进行讨论：

- 如果第 $i+1$ 个部分为空：那么用两条路径来表示当前值即可。
- 如果第 $i+1$ 个部分非空：记第 $i+1$ 个部分需要使用第 $v_3$ 个上部点，第 $v_4$ 个上部点。
  - 如果 $v_3\neq 2$：
    - 第一条路径由第 $i$ 部分第 $v_1$ 个上部点到第 $i+1$ 部分的第 $(v_3+7) \bmod 8$ 个下部点；
    - 第二条路径由第 $i$ 部分的中心点连向第 $i+1$ 部分的第 $v_4$ 个上部点；
  - 如果 $v_3=2$：因为无法在第一条路径就构造出第 $i+1$ 部分的 $1$，所以需要使用一些特殊构造方法。具体构造是：
    - 第一条路径由第 $i$ 部分第 $6$ 个上部点到第 $i$ 部分第 $7$ 个上部点；
    - 第二条路径由第 $i$ 部分第 $v_1$ 个上部点（可能需要按上述方式进行特殊构造）到第 $i+1$ 部分第 $v_4$ 个上部点。

总之就是：因为删去了第 $2$ 个上部点，导致现在有 $16$ 的缺口。那么就需要在第二条路径构造 $1$ 时来把这个缺口补回来，如果第二条路径原来不需要构造 $1$，那么在第 $i+1$ 部分提前操作，使得它需要需要构造 $1$。

时间复杂度 $O(n+k)$。作者偷懒，使用了 `unordered_map`，于是下面参考代码是 $O((n+k)\log n)$ 的。

```c++
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define Inf (1ll<<60)
#define For(i,s,t) for(int i=s;i<=t;++i)
#define Down(i,s,t) for(int i=s;i>=t;--i)
#define ls (i<<1)
#define rs (i<<1|1)
#define lowbit(x) ((x)&(-(x)))
#define End {printf("NO\n");exit(0);}
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef pair<int,int> pii;
inline void ckmx(int &x,int y){x=(x>y)?x:y;}
inline void ckmn(int &x,int y){x=(x<y)?x:y;}
inline void ckmx(ll &x,ll y){x=(x>y)?x:y;}
inline void ckmn(ll &x,ll y){x=(x<y)?x:y;}
inline int min(int x,int y){return x<y?x:y;}
inline int max(int x,int y){return x>y?x:y;}
inline ll min(ll x,ll y){return x<y?x:y;}
inline ll max(ll x,ll y){return x>y?x:y;}
#define DEBUG 0
const int N=70;
int n;
struct Edge{int from,to,dis;}e[N<<1];
int num,h[N];
void add(int f,int t,int d){e[++num]=Edge{h[f],t,d},h[f]=num;}
struct Node{
    int u,v,w;
    Node(int _u=0,int _v=0,int _w=0){
        u=_u,v=_v,w=_w;
    }
};
vector<Node> path;
unordered_map<int,int> rk;
void solve_gen(int id){
    int pw=(1<<(id*6-6));
    int p=(id==1 ? 1 : rk[(pw>>3)*5+(pw>>6)]);
    rk[pw]=p;
    For(i,1,7){
        if(i==1){
            if(id==1){
                rk[pw*i+pw]=++n;
                path.emplace_back(n,p,pw*i);
                add(n,p,pw*i),add(p,n,pw*i);
            }
            rk[pw*i*8+pw]=++n;
            path.emplace_back(n,p,pw*i*8);
            add(n,p,pw*i*8),add(p,n,pw*i*8);
        }
        else if(i==2 && (id==1 || id==3)){
                rk[pw*i+pw]=++n;
                path.emplace_back(n,p,pw*i);
                add(n,p,pw*i),add(p,n,pw*i);
        }
        else{
            rk[pw*i+pw]=++n;
            path.emplace_back(n,p,pw*i);
            add(n,p,pw*i),add(p,n,pw*i);
            rk[pw*i*8+pw]=++n;
            path.emplace_back(n,p,pw*i*8);
            add(n,p,pw*i*8),add(p,n,pw*i*8);
        }
    }
}
void Generate(){
    int pw=1;
    n=1;
    rk[0]=1;
    For(Tim,1,5) solve_gen(Tim);
    printf("%d\n",n);
    for(auto [u,v,w] : path)
        printf("%d %d %d\n",u,v,w);
    assert(n<=65);
    fflush(stdout);
}
vector<pii> ans;
bool flag;
void calc(int id,int& x){
    int pw=(1<<(id*6-6));
    int v1=(x&(pw*7));
    int v2=(x&(pw*8*7));
    int c1=((x>>(id*6-6))&7);
    int c2=((x>>(id*6-3))&7),tot=c2*8+c1;
    int p1;
    if(!flag){
        if(rk[v1+pw] && rk[v2+pw]){
            ans.emplace_back(rk[v1+pw],rk[v2+pw]);
            return;
        }
        if(rk[v2+pw] && c1==1){
            ans.emplace_back(rk[(pw>>3)*3+(pw>>6)],rk[v2+pw]);
            return;
        }
        assert(c2==2 && id!=5);
        int pw1=(1<<(id*6));
        int nxt_v1=(x&(pw1*7));
        int nxt_v2=(x&(pw1*8*7));
        int nxt_c1=((x>>(id*6))&7);
        int nxt_c2=((x>>(id*6+3))&7),nxt_tot=nxt_c2*8+nxt_c1;
        if(!nxt_tot){
            if(tot!=16){
                ans.emplace_back(rk[pw*7+pw],rk[pw*8+pw]);
                tot-=15;
                c1=(tot%8),c2=(tot/8);
                ans.emplace_back(rk[c1*pw+pw],rk[c2*8*pw+pw]);
            }
            else{
                ans.emplace_back(rk[pw*6+pw],rk[pw*8+pw]);
                tot-=14;
                c1=(tot%8),c2=(tot/8);
                ans.emplace_back(rk[c1*pw+pw],rk[c2*8*pw+pw]);
            }
            flag=1;
            return;
        }
        if(c1==1 && id!=1) p1=rk[(pw>>3)*3+(pw>>6)];
        else p1=rk[v1+pw];
        if(nxt_c1!=2){
            int delta=(nxt_c1+7)%8;
            x-=pw1*delta;
            nxt_v2=(x&(pw1*8*7));
            ans.emplace_back(p1,rk[delta*pw1+pw1]);
            ans.emplace_back(rk[nxt_v2+pw1],rk[pw]);
            flag=1;
            return;
        }
        else{
            ans.emplace_back(rk[pw*8*6+pw],rk[pw*8*7+pw]);
            ans.emplace_back(rk[nxt_v2+pw1],p1);
            flag=1;
            return;
        }
        return;
    }
    flag=0;
}
ll tr[N][N];
void init_check(){
    For(i,1,n)
        For(j,1,n)
            tr[i][j]=(i==j ? 0 : (1ll<<50));
    For(u,1,n)
        for(int i=h[u];i;i=e[i].from){
            int v=e[i].to;
            tr[u][v]=e[i].dis;
        }
    For(k,1,n)
        For(i,1,n)
            For(j,1,n)
                ckmn(tr[i][j],tr[i][k]+tr[k][j]);
}
bool check(int x){
    ll res=0;
    for(auto [u,v] : ans){
        assert(1<=u && u<=n && 1<=v && v<=n);
        res+=tr[u][v];
    }
    return res==x;
}
void solve(){
    int x;
    scanf("%d",&x);
    int k=x;
    flag=0;
    ans.clear();
    For(i,1,5)
        calc(i,x);
    printf("%d\n",ans.size());
    for(auto [u,v] : ans)
        printf("%d %d\n",u,v);
    putchar('\n');
#if DEBUG
    assert(ans.size()<=5);
    bool res=check(k);
    assert(res);
#endif
    fflush(stdout);
}
int main()
{
    Generate();
#if DEBUG
    init_check();
#endif
    int T;
    scanf("%d",&T);
    while(T--) solve();
    return 0;
}
```
