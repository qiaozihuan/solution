注意到 $k$ 只能等于 $2$ 或 $3$，考虑分讨一下。

当 $k=2$ 时，就是求要使得两个物品不相邻的方案数，考虑转化为总方案减去不合法方案，总方案很简单是 $\binom{nm-t}{2}$，但是在有障碍格子的情况下，求出两个物品相邻的方案似乎也不太好做。

我们考虑再转化一下，把这个矩阵看作是一个图，每个点都向相邻的点连边，那相邻的方案数就是这个图的边数，因为无向图的边数等于度数之和除以二，所以我们考虑维护每个度数有多少个点，记为 $cnt_i$。

最初的各点度数根据图的形态分讨一下，每加入一个障碍格子，把 $cnt_0$ 增加，把它的相邻格子的度数都减一，我们可以用一个 map，只维护出现了的格子。

最后 $k=2$ 的答案就是 $\binom{nm-t}{2}-\frac{cnt_1+2cnt_2+3cnt_3+4cnt_4}{2}$，记后面一项为 $c$，注意值域太大我们并不能求组合数，这里直接写为 $\frac{(nm-t)(nm-t-1)}{2}$ 即可。

考虑 $k=3$ 怎么做，还是考虑总方案减去不合法方案，总方案 $\binom{nm-t}{3}$，也是可以直接拆开求的。

考虑求放三个物品存在相邻的方案数，考虑容斥，先钦定两个物品相邻，第三个随意，方案数是 $c\times (nm-t-2)$，就是上面提到的两点相邻的方案数乘上第三个点随意放的方案数，但是这会算重，重复的部分显然就是三个点都相邻的方案数。

考虑怎么计数这个三点相邻结构，画一下这三个点的结构，发现他们一定有一个中间点，即长条的中点和直角形的拐点，我们考虑中间点的位置，还是从矩形图上来考虑，发现就是在它的边里选两条，所以我们的方案数为 $\sum_{i=2}^4\binom{i}{2}cnt_i$。

最终答案即为 $\binom{nm-t}{3}-c\times (nm-t-2)+\sum_{i=2}^4 \binom{i}{2}cnt_i$。

时间复杂度 $O(t\log t)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define _int __int128
#define ull unsigned long long
#define pii pair<int,int>
#define fst first
#define scd second
#define pq priority_queue
#define mkp make_pair
#define popcount(x) __builtin_popcount(x)
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define rof(i,r,l) for(int i=r;i>=l;i--)
#define endl '\n'
int T,n,m,k,t,tot;
const int N = 2e4+10,mod=1e9+7;
int qpow(int a,int b){
    int res=1;
    while(b){
        if(b&1)res=(res*a)%mod;
        a=(a*a)%mod;
        b>>=1;
    }
    return res;
}
int x[N],y[N],cnt[5],d[5*N],dir[4][2]={0,1,0,-1,1,0,-1,0};
map<pii,int>mp;
void newd(int x,int y){
    mp[{x,y}]=++tot;
    d[tot]=(x>1)+(x<n)+(y>1)+(y<m);
}
void modify(int x,int y){
    if(!mp[{x,y}]){
        newd(x,y);
    }
    cnt[0]++;cnt[d[mp[{x,y}]]]--;d[mp[{x,y}]]=-1;
    for(int i=0;i<4;i++){
        int nx=x+dir[i][0],ny=y+dir[i][1];
        if(nx>=1&&nx<=n&&ny>=1&&ny<=m&&d[mp[{nx,ny}]]!=-1){
            if(!mp[{nx,ny}]){
                newd(nx,ny);
            }
            cnt[d[mp[{nx,ny}]]]--;
            d[mp[{nx,ny}]]--;
            cnt[d[mp[{nx,ny}]]]++;
        }
    }
}
inline void add(int &x,int y){
    x=(x+y>=mod)?x+y-mod:x+y;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>T;
    int inv2=qpow(2,mod-2),inv6=qpow(6,mod-2);
    while(T--){
        tot=0;mp.clear();
        cin>>n>>m>>k>>t;
        fill(cnt,cnt+5,0);
        if(n==1&&m==1){
            cnt[0]=1;
        }else if(n==1||m==1){
            cnt[1]=2;
            cnt[2]=max(n,m)-2;
        }else{
            cnt[2]=4;
            cnt[3]=2*(n-2)+2*(m-2);
            cnt[4]=(n-2)*(m-2);
        }
        fo(i,1,t){
            cin>>x[i]>>y[i];
            modify(x[i],y[i]);
        }
        int bk=0;
        int all=(n*m-t+mod)%mod;
        all=((all-1+mod)%mod*all%mod)%mod*inv2%mod;
        int c=(cnt[1]+cnt[2]*2+cnt[3]*3+cnt[4]*4)%mod*inv2%mod;
        bk=(all-c+mod)%mod;
        if(k==2){    
            cout<<bk<<endl;
            continue;
        }
        int tk;
        int tal=(n*m-t+mod)%mod;
        tk=(tal*(tal-1+mod)%mod)%mod;
        tk=(tk*(tal-2+mod)%mod)%mod;
        tk=(tk*inv6)%mod;
        int ilg=c*((n*m-t-2+mod)%mod)%mod;
        ilg%=mod;
        add(ilg,(mod-cnt[2])%mod);
        add(ilg,(mod-3*cnt[3]%mod)%mod);
        add(ilg,(mod-6*cnt[4]%mod)%mod);
        add(tk,(mod-ilg)%mod);
        cout<<tk<<endl;
    }
    return 0;
}
```
