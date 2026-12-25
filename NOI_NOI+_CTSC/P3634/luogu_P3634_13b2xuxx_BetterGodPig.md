## 守卫

$p.s.$ ：本蒟蒻一直想不懂这道题，是在借鉴了大佬的[这篇](https://www.luogu.com.cn/blog/Mikazuki-Munechika/solution-p3634)博客后才理解的，所以这篇题解可能是对前面指的那一篇的补充。

>  题意简述：给定01区间 $[1,n]$ 与若干条件，第 $i$ 条件会限制区间 $[l_i,r_i]$ 是否有1，整个区间共有k个1，求那些位置必须是1。

首先，抛开1的数量的约束条件不管，这个题就变成了区间选点问题，贪心即可。

那么就有基本的想法就是，把不被覆盖的区间去掉后贪心处理剩下的区间。

### 关于去掉不覆盖区间

显然的想法是进行标记，这里就涉及到两种思路，线段树区间加和差分区间修改，这里选择第二种，统计完过后做一次前缀和得到答案。

### 几种情况

在去掉了不被覆盖的区间后，如果剩下的位置刚好有 $\text{k}$ 个，那么就可以把这些位置全部输出。

而对于剩下的情况，我们可以这样处理。

讨论两个区间之间的位置关系，如果是包含关系，显然可以去掉更大的那个区间，保留内层区间，即左端点更大但右端点更小的区间，这一部分可以先以左端点为关键字排序在使用单调栈维护。而对于有交集的区间，显然放在左边那个区间的右端点是更优的选择，那么为了统一处理方式，我们将无交集的也把点放在区间的最右端点，因为这样显然不会对答案造成影响。

然后就可以按照区间选点的板子贪心求前i个和后i个区间的最小点数，对每个区间判断时，首先如果 $l = r$ 那么这个区间就是必须要放的，然后再判断如果这个点不放是否合法，如果不合法就是必须要放的了，判断合法的过程即是找到覆盖当前区间右端点左边一个的位置的区间，找到前后的加起来，看是否会超过。

```cpp
#include <bits/stdc++.h>
#define pii pair<int,int>
#define mp make_pair
#define pb emplace_back
using namespace std;
const int NN = 1e5+5;
int maxn = -1,minn = 1e9+5;
int n,m,k,cnt;
int det[NN],ori[NN];
int l[NN],r[NN];
int pre[NN],nxt[NN];
vector<pii> g;
int ans[NN],tot;
int main(){
    cin>>n>>k>>m;
    for(int i(1);i <= m;++i){
        int ll,rr,opt;
        cin>>ll>>rr>>opt;
        if(!opt) ++det[ll],--det[rr+1];
        else g.pb(mp(ll,rr));
    }
    for(int i(1);i <= n;++i){
        det[i] += det[i-1];
        if(!det[i]) l[i] = r[i] = ++cnt,ori[cnt] = i;
    }
    if(cnt == k){
        for(int i(1);i <= cnt;++i){
            cout<<ori[i]<<'\n';
        }
        return 0;
    }
    for(int i(1);i <= n;++i){
        if(!l[i]) l[i] = l[i-1];
    }
    for(int i(n);i;--i){
        if(!r[i]) r[i] = r[i+1];
    }
    for(auto &tmp:g){
        tmp.first = r[tmp.first];
        tmp.second = l[tmp.second];
    }
    sort(g.begin(),g.end());
    stack<pii> s;
    for(auto tmp:g){
        while(s.size() && s.top().second >= tmp.second) s.pop();
        s.push(tmp);
    }
    g.clear();
    while(!s.empty()){
        g.pb(s.top());
        s.pop();
    }
    sort(g.begin(),g.end());
    for(int i(0);i < g.size();++i){
        if(!i) maxn = g[i].second,pre[i] = 1;
        if(g[i].first > maxn) pre[i] = pre[i-1]+1,maxn = g[i].second;
        else pre[i] = pre[i-1];
    }
    for(int i(g.size()-1);i>=0;--i){
        if(g[i].second < minn) nxt[i] = nxt[i+1]+1,minn = g[i].first;
        else nxt[i] = nxt[i+1];
    }
    for(int i(0);i < g.size();++i){
        if(g[i].first == g[i].second){
            ans[++tot] = ori[g[i].second];
            continue;
        }
        if(pre[i] != pre[i-1]+1 && i) continue;
        register int tmp = g.size(),l = i+1,r = g.size()-1;
        while(l <= r){
            int mid = (l+r)>>1;
            if(g[mid].first >= g[i].second){
                tmp = mid;
                r = mid-1;
            }else{
                l = mid+1;
            }
        }
        if(pre[i]+nxt[tmp] >= k) ans[++tot] = ori[g[i].second];
    }
    if(!tot){
        cout<<-1;
        exit(0);
    }
    for(int i(1);i <= tot;++i){
        cout<<ans[i]<<'\n';
    }
    return 0;
}
```
