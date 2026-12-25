考虑到路径条数为 $2$ 的充要条件，显然，假如我们从 $l$ 一直跳到最靠右能跳到的点直到 $r$，和从 $r$ 一直左跳直到 $l$（设两个分别跳到的集合为 $S_1,S_2$），那么 $S_1$ 和 $S_2$ 绝对只有一个元素不同且差为 $1$。

枚举这个差的元素，设为 $i-1,i$，那么记 $x$ 能跳到最左边的元素为 $pre_x$，最右边的为 $suf_x$，那么需要满足 $pre_{i-1}=pre_i<i-1,suf_{i-1}=suf_i>i,suf_{pre_i}=i,pre_{suf_{i-1}}=i-1$，即 $i-1,i$ 左右跳的位置是一样的，$i-1,i$ 左右跳的位置能跳到这两个位置，记 $f_i$ 为只考虑 $[1,i]$ 经过 $i$ 的路径数量，$g_i$ 为只考虑 $[i,n]$ 经过 $i$ 的路径数量，那么满足条件后贡献为 $f_{pre_i}\times g_{suf_i}$。

发现无法通过样例一的第二组，原因是假如我们起点为 $x$ 走到 $i-1,i$ 后再走相同的，也能满足条件，于是这样的 $x$ 需要满足 $suf_x=i$，且 $suf_{i-1}=suf_i>i,pre_{suf_{i-1}}=i-1$，我们记一下有多少个 $suf_x=i$，设为 $c_0$，那么贡献为 $c_0\times g_{suf_i}$，同理，$pre_x=i-1$ 也会造成贡献，条件与上面类似，设有 $c_1$ 个 $pre_x=i-1$ 那么贡献为 $f_{pre_i}\times c_1$。然后 $c_0,c_1$ 间也有贡献，为 $c_0\times c_1$。

$pre,suf$ 是容易预处理的，双指针即可，$f,g$ 预处理也是容易的，假如 $pre_{suf_i}=i$，那么 $f_{suf_i}\gets f_{suf_i}+f_i$，即所有经过 $i$ 的前缀路径都能经过 $suf_i$，否则 $f_{suf_i}\gets f_{suf_i}+1$，即只有从 $i$ 出发的路径合法。$g$ 同理，倒着来一遍即可。

时空复杂度 $O(n)$，大样例跑得很快。

~~代码等下发选手代码。~~

随机复现了一下，虽然感觉有点不同。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

const int N=2e6+5;
int n,d,a[N];
int pre[N],suf[N],pr[N],sf[N],f[N],g[N];
void solve(){
    cin>>n>>d;
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=1;i<=n;i++) pr[i]=sf[i]=f[i]=g[i]=0;
    queue<int> q;
    for(int i=1;i<=n;i++){
        q.push(i);
        while(q.size()&&a[i]-a[q.front()]>d) q.pop();
        pre[i]=q.front();
    }
    while(!q.empty()) q.pop();
    for(int i=n;i>=1;i--){
        q.push(i);
        while(q.size()&&a[q.front()]-a[i]>d) q.pop();
        suf[i]=q.front();
    }
    for(int i=1;i<=n;i++){
        f[i]++;
        if(suf[i]>i&&pre[suf[i]]==i){
            f[suf[i]]+=f[i];
        }
        else if(suf[i]>i){
            f[suf[i]]++;
        }
        if(suf[i]>i) pr[suf[i]]++;
    }
    for(int i=n;i>=1;i--){
        g[i]++;
        if(pre[i]<i&&suf[pre[i]]==i){
            g[pre[i]]+=g[i];
        }
        else if(pre[i]<i){
            g[pre[i]]++;
        }
        if(pre[i]<i) sf[pre[i]]++;
    }
    int res=0;
    for(int i=2;i<=n;i++){
        bool fg=0,f1=0,f2=0;
        if(pre[i-1]==pre[i]&&suf[i-1]==suf[i]&&pre[i-1]<i-1&&suf[i]>i&&pre[suf[i]]==i-1&&suf[pre[i]]==i){
            fg=1;
            res+=f[pre[i]]*g[suf[i]];
        }
        if(suf[i-1]==suf[i]&&suf[i]>i&&pre[suf[i]]==i-1){
            res+=(pr[i]-fg)*g[suf[i]];
            if(!fg) f1=1;
        }
        if(pre[i-1]==pre[i]&&pre[i]<i-1&&suf[pre[i]]==i){
            res+=f[pre[i]]*(sf[i-1]-fg);
            if(!fg) f2=1;
        }
        int c0=pr[i]-(suf[i-1]==i?1:0);
        int c1=sf[i-1]-(pre[i]==i-1?1:0);
        res+=(c0-f2-fg)*(c1-f1-fg);
    }
    cout<<res<<"\n";
}

signed main(){
    ios::sync_with_stdio(0),cin.tie(0);
    int _,T;cin>>_>>T;while(T--) solve();
    return 0;
}
```
