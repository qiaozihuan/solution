一开始用的是递归来遍历树，卡常卡了好几面，结果改成欧拉序遍历跑的飞快，冲到了第三优解，遂作此篇。

题意很抽象，其实就是给定一棵字符集为 $[1,10^5]$ 中的整数的字符树，每次询问一个模式串，问其与所有从 $1$ 号节点出发的路径所组成的字符串中最大的不交匹配次数是多少。

首先考虑如何计算一个字符串最大的不交匹配次数，设其长度为 $k$，先计算出它的哈希值 $x$，然后只需要在遍历树的过程中记录当前节点到其 $k-1$ 级祖先组成的字符串哈希值 $y$ 是否与 $x$ 相等，如果相等，就从上一个匹配点看是否能转移即可，最后记得回溯一下就好了。

初看感觉不太可做，但是当你观察到 $\sum m_i\le 10^5$ 时，你会发现 $m_i$ 的种类数其实是 $\sqrt{\sum m_i}$ 级别的，如果对每一种 $m_i$，只用一次遍历就能把相同 $m_i$ 的询问都处理出来，那么复杂度将会是 $O(q \sqrt{\sum m_i})$，理论完全可以过。

我们考虑把询问存到哈希表上，在遍历的过程中，如果当前节点到其 $k-1$ 级祖先组成的字符串哈希值 $y$ 在哈希表中出现，那么进行转移就行了，一次节点至多进行一次转移，复杂度是正确的。

不过如果跑 $\sqrt{\sum m_i}$ 次递归遍历，非常有可能会超时，尤其是对于我这种不会卡常的人来讲，简直就是地狱，所以我们可以预先跑一遍递归遍历，来把树的欧拉序存下来，这样后面 $\sqrt{\sum m_i}$ 次都可以直接用欧拉序来遍历了。

历经了整个卡常过程的代码，非常丑。

```cpp
#include<bits/stdc++.h>
using namespace std;

#define rep(i,l,r) for(int i=(l);i<=(r);++i)
#define per(i,l,r) for(int i=(r);i>=(l);--i)
#define pr pair<int,int>
#define fi first
#define se second
#define pb push_back

#define N 100003
#define ll unsigned int
// #define int long long

const ll m1=100003;
int T,n,q,a[N],d[N],idx[N],fa[N],cnt,pre[N],dp[N],ans[N],ha[N],len,opt[N*2],now[N],lst[N],num;
bitset<N>ex;
unordered_map<ll,int>id;
ll pw1[N],b[N];
vector<int>e[N];

inline void clr(){
    id.clear();

    num=cnt=0;

    rep(i,1,n){
        ex[i]=0;
        pre[i]=dp[i]=ans[i]=0;
        e[i].clear();
    }
}

inline void dfs0(int k,int f){
    d[k]=d[f]+1;
    fa[k]=f;

    opt[++num]=k;

    for(int x:e[k]){
        if(x==f){
            continue;
        }

        dfs0(x,k);
    }

    opt[++num]=k+n;
}

#define getchar_unlocked getchar

inline int rd(){
	int x=0,f=1;
	
	char c=getchar_unlocked();
	
	while(!isdigit(c)){
		if(c=='-')f=-1;
		c=getchar_unlocked();
	}
	while(isdigit(c)){
		x=10*x+c-'0';
		c=getchar_unlocked();
	}
	
	return x*f;
}

// #undef getchar_unlocked

inline void dfs(int k){
    idx[d[k]]=a[k];
    ha[k]=ha[fa[k]]*m1+a[k];
    
    if(d[k]>len){
        ha[k]-=pw1[len]*idx[d[k]-len];
    }

    if(id.count(ha[k])&&d[k]>=len){
        ll u=id[ha[k]];
        int p=pre[u];

        if(d[p]<=d[k]-len){
            now[k]=u;
            lst[k]=p;

            dp[u]++;
            pre[u]=k;

            ans[u]=max(ans[u],dp[u]);
        }
    }
}

inline void ref(int k){
    if(now[k]){
        pre[now[k]]=lst[k];
        dp[now[k]]--;
    }
}

inline void sol(){
    n=rd();q=rd();

    clr();

    rep(i,1,n){
        a[i]=rd();
    }

    int u,v;
    rep(i,1,n-1){
        u=rd();v=rd();

        e[u].pb(v);
        e[v].pb(u);
    }

    dfs0(1,0);

    rep(i,1,q){
        int m;
        ll x,ha=0;

        m=rd();

        rep(j,1,m){
            x=rd();
            ha=ha*m1+x;
        }

        ex[m]=1;

        if(!id.count(ha)){
            id[ha]=++cnt;
        }

        int p=id[ha];
        b[i]=p;
    }

    rep(tmp,1,n){
        if(!ex[tmp]){
            continue;
        }
        // cout<<"len "<<len;

        rep(i,1,n){
            now[i]=lst[i]=0;
        }

        len=tmp;

        rep(i,1,num){
            // cout<<opt[i]<<' ';

            if(opt[i]<=n){
                dfs(opt[i]);
            }
            else{
                ref(opt[i]-n);
            }
        }
    }

    rep(i,1,q){
        cout<<ans[b[i]]<<"\n";
    }
}

signed main(){
    // freopen(".in","r",stdin);
    // freopen(".out","w",stdout);
    // ios::sync_with_stdio(0);
    // cin.tie(0);cout.tie(0);

    pw1[0]=1;
    rep(i,1,1e5){
        pw1[i]=pw1[i-1]*m1;
    }

    cin>>T;
    while(T--){
        sol();
    }

    return 0;
}
```
