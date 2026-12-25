这里给出一个单根号做法。

设 $dp_i$ 表示从 $1$ 走到 $i$ 的最大值，显然
$$
dp_i=h_i+\max_{1\le j<i} dp_j+\lfloor\frac{i-j}{k}\rfloor\times d
$$
观察这个式子的性质，发现瓶颈在于 $\lfloor\frac{i-j}{k}\rfloor$ 这一部分。考虑类似于数论分块的做法，把 $\lfloor\frac{i-j}{k}\rfloor$ 相同的部分统一用数据结构转移，复杂度是 $O(\frac{n^2}{k}\log n)$。考虑根号平衡，如果对于 $k$ 较小的部分有 $O(nk)$ 级别的转移，拼在一起即可。考虑枚举 $\mod k$ 意义下的余数进行转移，显然在一种余数内部，可以把式子拆开，开一个堆维护所有位置及对应的 $dp_j+D\lfloor\frac{j}{k}\rfloor$，每次枚举余数，将堆里所有 $j+t_j<i$ 的位置弹出。由于每一个位置只会被压进堆一次，枚举余数里面只会用到 `pop` 没有 `push`，因此复杂度是 $O(nk+n\log n)$ 的。

下面考虑把第一部分优化成 $O(\frac{n^2}{k})$ 的。仔细分析，我们有 $\frac{n^2}{k}$ 次查询和 $n$ 次修改。如果主动转移显然不容易把区间 chkmx 做到 $O(1)$，考虑被动转移。$t$ 的限制非常的烦，因此我们考虑倒过来 dp。这样我们只需要取 $i,i+t_i$ 范围内的东西就行。暴力跳每一个 $\div k$ 向下取整值相同的区间，用 st 表维护，每次在新的位置更新 st 表就做完了。
```cpp
#include<bits/stdc++.h>
#ifndef __linux__
#define gc getchar
#define pc putchar
#else
#define gc getchar_unlocked
#define pc putchar_unlocked
#endif
#define ll long long
#define i128 __int128
#define ull unsigned long long
#define ui unsigned int
#define pii pair<int,int>
#define pll pair<ll,ll>
#define pull pair<ull,ull>
#define db double
#define ld long double
#define fi first
#define se second
#define vi vector<int>
#define rep(i,a,b) for(int i=a;i<=b;++i)
#define per(i,a,b) for(int i=a;i>=b;--i)
#define debug(x) cerr<<#x<<'='<<x<<'\n'
using namespace std;
namespace IO{
    template<typename T>
    inline void read(T &x){
        x=0;bool f=1;
        char c=gc();
        while(c<'0'||c>'9'){if(c=='-')f=0;c=gc();}
        while(c>='0'&&c<='9') x=(x<<1)+(x<<3)+(c^48),c=gc();
        x=f?x:-x;
    }
    template<typename T>
    void write(T x){
        if(x<0) pc('-'),x=-x;
        if(x>9) write(x/10);
        pc(x%10+'0');
    }
    inline void read(char &x){while(isspace(x=gc()));}
    inline void read(string &x){
        x.clear();
        char c=gc();
        while(isspace(c)&&c!=EOF) c=gc();
        while(!isspace(c)&&c!=EOF) x.push_back(c),c=gc();
    }
    inline void write(char x){pc(x);}
    inline void write(string x){for(auto c:x) pc(c);}
};using namespace IO;
const int N=5e5+5;
int n,k,d;
int a[N],t[N];
ll dp[N];
struct node{
    int p;ll v;
    friend bool operator<(node a,node b){
        return a.v<b.v;
    }
};
priority_queue<node>q[N];
struct ST{
    ll st[20][N];
    inline void add(int p,ll k){
        st[0][p]=k;
        rep(j,1,19){
            if(p+(1<<j)-1>n) break;
            st[j][p]=max(st[j-1][p],st[j-1][p+(1<<(j-1))]);
        }
    }
    inline ll ask(int l,int r){
        int k=__lg(r-l+1);
        return max(st[k][l],st[k][r-(1<<k)+1]);
    }
}st;
signed main(){
    read(n),read(k),read(d);
    rep(i,1,n) read(a[i]);
    rep(i,1,n-1) read(t[i]);
    if(k<=400){
        dp[1]=a[1],q[1%k].push({1,dp[1]+(1ll*d*(1/k))});
        rep(i,2,n){
            ll res=-1e18;
            rep(j,0,k-1){
                while(!q[j].empty()){
                    auto[p,v]=q[j].top();
                    if(p+t[p]<i){
                        q[j].pop();
                        continue;
                    }
                    break;
                }
                if(!q[j].empty()) res=max(res,q[j].top().v-1ll*d*(i/k)+((i%k)<j)*d);
            }
            dp[i]=res+a[i];
            q[i%k].push({i,dp[i]+1ll*d*(i/k)});
        }
        write(dp[n]);
    }else{
        dp[n]=a[n],st.add(n,dp[n]);
        per(i,n-1,1){
            dp[i]=-1e18;
            int l=i+1,r=i+k-1;ll c=0;
            while(l<=i+t[i]){
                if(r>i+t[i]) r=i+t[i];
                dp[i]=max(dp[i],st.ask(l,r)-c);
                c+=d,l=r+1,r=l+k-1;
            }
            dp[i]+=a[i];
            st.add(i,dp[i]);
        }
        write(dp[1]);
    }
    return 0;
}
```
