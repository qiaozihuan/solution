我们一看到题就知道这题是要用回文结构刻画。

我只想到了 PAM，然后就有了这篇题解（

考虑建出 PAM，并且在每一个极长回文串的右端点处挂上 $r$ 这个点，这就意味着对于这个回文串的祖先而言，他们都必须异或上 $\frac {r+r-len+1}{2}$，对于下取整直接讨论 $len$ 的奇偶性即可。

转换一下式子就变成了 $r-\frac{len}2$ 的形式，然后，我们考虑暴力，求子树内的，然后就能获得 90pts（

我在这里想了能不能像 trie 一样全局 +1，然后合并维护，但是空间好像炸了，需要压缩二度点（不清楚能不能过）

考虑拆位，那么对于每一位而言能贡献到 $1$ 的就是一段区间，用 BIT 维护一下。

此时我们的复杂度是 $O(n \log^2n)$ 的，感觉很危险。

我们尝试在最大值个数小的时候跑暴力，个数大的时候跑 BIT。

发现完全没法卡，因为这个数据依赖于回文串的性质。

于是好像就跑得和标算一样块了（

```cpp
#include <bits/stdc++.h>
#define pb push_back
#define pii pair<int,int>
#define fi first
#define se second
using namespace std;
const int INF=1e6+5;
const int B=105;
string s1;
int son[INF][29],V[INF],dfn[INF],L[INF],L3[INF];
int pre[INF],sz[INF],tot,fa[INF],len[INF];
vector <int> v3[INF],e[INF];
int Get(int x,int i) {
    while (i-len[x]-1<1 || s1[i-len[x]-1]!=s1[i]) x=fa[x];
    return x;
}
int K,sum3;
void DFS(int x) {
    dfn[++dfn[0]]=x;pre[x]=dfn[0];sz[x]=1;
    for (int v:e[x]) DFS(v),sz[x]+=sz[v];
}

int tree[INF*2],ans[INF],li;
void add(int x,int y) {x++;for (int i=x;i<=li;i+=i&-i) tree[i]^=y;}
int query(int x) {x++;x=min(x,li);int sum=0;for (int i=x;i;i-=i&-i) sum^=tree[i];return sum;}
vector<pii> A[INF];
void solve() {
    for (int w=0;w<=tot+3;w++) {
        for (int i=0;i<26;i++)
            son[w][i]=0;
        len[w]=fa[w]=ans[w]=0;
        v3[w].clear();
        e[w].clear();
        A[w].clear();
    }
    dfn[0]=0;
    tot=1;fa[0]=1;
    len[0]=0;len[1]=-1;
    cin>>s1;int n=s1.size(); s1=" "+s1;
    int la=0;
    for (int i=1;i<=n;i++) {
        int it=Get(la,i);
        if (!son[it][s1[i]-'a']) {
            int now=++tot;
            fa[now]=son[Get(fa[it],i)][s1[i]-'a'];
            son[it][s1[i]-'a']=now;
            len[now]=len[it]+2;
        } 
        la=son[it][s1[i]-'a'];
        v3[la].pb(i-1);
    }
    for (int i=0;i<=tot;i++)
        if (i!=1) e[fa[i]].pb(i);
    DFS(1);
    for (int i=2;i<=tot;i++) {
        L[i]=len[i];L[i]--;
        if (L[i]&1) L[i]++;
        L[i]>>=1;
    }
    
    for (int i=2;i<=tot;i++) 
        A[pre[i]+sz[i]-1].pb({L[i],i}),
        A[pre[i]-1].pb({L[i],-i});
    int RR=dfn[0];
    int res=0;
    for (int p=19;~p;p--) {
        li=(1ll<<(p+1));
        for (int i=1;i<=RR;i++) {
            for (int u:v3[dfn[i]]) add(u&((1ll<<(p+1))-1),1);
            for (pii it:A[i]) {
                int xx=it.fi&((1ll<<(p+1))-1);
                if (it.se>0) 
                    L3[it.se]^=query(li)^query((1<<p)+xx-1)^query(xx-1);
                else L3[-it.se]^=query(li)^query((1<<p)+xx-1)^query(xx-1);
            }
        }
        int Max=0,sum3=0,R1=0;
        for (int i=2;i<=tot;i++) {
            if (L3[i]&1) ans[i]^=(1ll<<p);
            Max=max(Max,ans[i]);
            if (Max<ans[i]) Max=ans[i],sum3=1;
            else if (Max==ans[i]) sum3++;
        }
        for (int i=2;i<=tot;i++)
            if (Max==ans[i]) R1=max(R1,pre[i]+sz[i]-1);
        for (int i=0;i<=tot;i++) L3[i]=0;
        for (int ww=0;ww<=li;ww++) tree[ww]=0;
        RR=min(RR,R1);
        if (sum3<=B) {
            for (int i=2;i<=tot;i++) {
                if (ans[i]!=Max) continue;
                int sum3=0;
                for (int w=pre[i];w<=pre[i]+sz[i]-1;w++) 
                    for (int u:v3[dfn[w]])
                        sum3^=u-L[i];
                res=max(res,sum3);
            }
            break;
        }
        // >=(1<<p)+L[i] 或者 <L[i] mod ((1<<(p+1)))
    }
    for (int w=2;w<=tot;w++)
        res=max(res,ans[w]);
    cout<<res<<"\n";
}
signed main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    int t=0;cin>>t;
    while (t--) solve();
    return 0;
}
```
