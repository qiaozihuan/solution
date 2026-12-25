赛时打到一半就去听 SegTree 讲题了，所以没切。

我们先思考一个能过 $n=3000$ 的做法。

下文记 $h(x)$ 表示 $x$ 最高位的 $1$ 在第几位，$x=0$ 时，我们令 $h(x)=30$（可以理解为 $+\infty$）。

考虑把 $\min$ 拆掉，不难发现，$\min$ 里面取 $a_i\oplus k$ 或 $a_j\oplus k$ 取决于 $k$ 的第 $h(a_i\oplus a_j)$ 位。

这时就可以逐位计算贡献了，考虑求出一个 $f_{i,j,0/1,0/1}$ 表示有多少个 $k$ 满足第 $i$ 位是 $0/1$，第 $j$ 位是 $0/1$，直接枚举从哪里开始顶不到 $m$ 即可 $O(\log^3V)$ 求解。

枚举 $i,j$，就得到了一个 $O(n^2\log V+\log^3 V)$ 的做法。

考虑优化，单独计算 $a_i=a_j$ 的部分，对于其他部分，发现 $a_i$ 对答案的贡献只和 $h(a_i\oplus a_j)$ 有关，只需要建 01trie，对每一个 $k$ 求出有多少个 $j$ 满足 $h(a_i\oplus a_j)=k$ 即可。

因为 $k$ 只有 $\log V$ 种，从大到小查就可以做到 $O(n\log V)$。 

总复杂度 $O(n\log V+\log^3 V)$。

代码：


```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define fi first
#define se second
#define mk make_pair
#define ll long long
#define sq(x) 1ll*(x)*(x)
#define ppc(x) __builtin_popcount(x)
using namespace std;
const int N=2e5+10,mod=998244353,inf=1e9+10;
int f[40][40][2][2];
int n,m;
int a[N];
int gp(int x,int p){
    return (x>>p)&1;
}
void Add(int &a,int b){
    a+=b;if(a>=mod) a-=mod;
}
struct trie{
    int trie[N<<5][2];
    int cnt[N<<5];
    int tot=1;
    void insert(int x){
        int now=1;cnt[now]++;
        for(int i=30;i>=0;i--){
            int op=gp(x,i);
            if(!trie[now][op]) trie[now][op]=++tot;
            now=trie[now][op];cnt[now]++;
        }
    }
}Trie;
int cnt[32];
void qry(int x){
    memset(cnt,0,sizeof(cnt));
    int now=1;
    for(int i=30;i>=0;i--){
        int op=gp(x,i);
        cnt[i]+=Trie.cnt[Trie.trie[now][op^1]];
        now=Trie.trie[now][op];
    }//cnt[30]+=Trie.cnt[now];
}
int calc(int x,int pos){
    int res=0;
    for(int k=0;k<=30;k++){
        Add(res,(1ll<<k)*f[pos][k][gp(x,pos)][gp(x,k)^1]%mod);
    }return res;
}int calc(int x){
    int res=0;
    for(int k=0;k<=30;k++){
        Add(res,(1ll<<k)*f[30][k][1][gp(x,k)^1]%mod);
        Add(res,(1ll<<k)*f[30][k][0][gp(x,k)^1]%mod);
    }return res;
}
int main(){
    cin>>n>>m;
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=0;i<=30;i++){
        for(int j=0;j<=30;j++){
            for(int o1=0;o1<=1;o1++){
                for(int o2=0;o2<=1;o2++){
                    if(i==j&&o1!=o2) continue;
                    int cnt=(i==j)?1:2;bool fl=1;
                    for(int k=30;k>=0;k--){
                        if(k==i||k==j){
                            cnt--;
                            if(k==i&&o1!=gp(m,k)){
                                fl=0;
                                if(!o1) Add(f[i][j][o1][o2],(1<<(k-cnt)));
                                break;
                            }
                            if(k==j&&o2!=gp(m,k)){
                                fl=0;
                                if(!o2) Add(f[i][j][o1][o2],(1<<(k-cnt)));
                                break;
                            }
                            continue;
                        }if(gp(m,k)){
                            //cout<<k<<' '<<cnt<<' ';
                            Add(f[i][j][o1][o2],(1<<(k-cnt)));
                        }
                    }
                    if(fl) if(((o1*(1<<i))|(o2*(1<<j)))<=m) Add(f[i][j][o1][o2],1);
                    //cout<<i<<' '<<j<<' '<<o1<<' '<<o2<<' '<<f[i][j][o1][o2]<<endl;
                }
            }
        }
    }for(int i=1;i<=n;i++) Trie.insert(a[i]);
    map<int,int> q;for(int i=1;i<=n;i++) q[a[i]]++;
    int ans=0;
    for(int i=1;i<=n;i++){
        qry(a[i]);
        for(int j=0;j<=30;j++){
            Add(ans,2ll*cnt[j]*calc(a[i],j)%mod);
        }//Add(ans,mod-calc(a[i],30));
    }for(auto ed:q){
        Add(ans,1ll*sq(ed.se)%mod*calc(ed.fi)%mod);
    }
    cout<<ans<<endl;
    return 0;
}
```
