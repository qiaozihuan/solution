猜结论神秘题。

注意到，区间长度的奇偶性，决定了操作序列的种类，所以我们可能需要分奇偶情况讨论。

尝试了一下，因为我太菜了，一眼瞪出来通用结论不是很容易。我们考虑寻找捷径，写个暴力，打表找规律。

对于奇数情况，在 $n=1,5,7,9$ 的时候，所有值域在 $[1,n]$ 内的不同序列，得到的答案都是序列的 $\max$ 值。然而 $n=3$ 却不是这样，比如 $\{1,3,2\}$ 这组数就只能得到答案 $2$。

$n$ 比较小的情况自然可以手玩，但我们需要证明 $n$ 比较大的时候，为什么答案也是 $\max$ 值。

假设 $\max$ 的存在性是唯一的（不唯一的时候，条件会更宽松）。考虑把 $=\max$ 的数视作 $1$，其余为 $0$，那么序列就形如 $00\dots0100\dots0$，且 $0$ 的个数为偶数，我们要尽量保留这个 $1$，不能让它与 $0$ 取 $\min$。

钦定左边的 $0$ 比右边更少，且 $n\geq5$。可以考虑不断操作左边，两次操作作为一组。最后，在某一次取 $\min$ 操作之前，$1$ 左边的 $0$ 个数会是 $0/1$。如果是 $0$ 个，那么原来左边的 $0$ 个数就是偶数个，那么右边也是偶数个，不断操作右边即可；如果是 $1$ 个，$\min$ 操作选在右边的 $0$ 进行（此时因为 $n\neq3$，所以右边 $0$ 的个数会 $\geq2$），然后 $\max$ 操作把 $1$ 左边的 $0$ 消除即可。

对于偶数情况，类似地，会发现 $n\geq8$ 的时候，答案一定是次大值，证明类似。

那么，对于区间长度 $\geq7$ 的所有情况，分别计算长度奇、偶情况的答案即可。具体地，用 $ll_i,l_i,r_i,rr_i$ 分别记录比位置 $i$ 大的左边第二个、第一个、右边第一个、第二个位置。

对于区间长度 $\leq6$ 的情况，我们没必要分类讨论，直接跑暴力搜索就可以了（需要记忆化区间中相对大小关系相同的情况）。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define fr first
#define sc second
#define pii pair<int,int>
#define yes cout<<"Yes\n"
#define no cout<<"No\n"
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
#define couts(x) cout<<setprecision(x)<<fixed
void Ios(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
}
const int N=1e6+5;
int n,a[N],l[N],ll[N],r[N],rr[N],rs,v[N],b[N];
pii p[N];
set<int>s;
#define c(x,y) ((i&1)?min(x,y):max(x,y))
int dfs(int w,int l,int r){
    if (w==r-l+1){
        vector<int>e;
        fo(i,l,r)
            e.push_back(a[i]);
        fo(i,1,r-l){
            e[v[i]-1]=c(e[v[i]-1],e[v[i]]);
            auto it=e.begin();
            fo(j,1,v[i])
                it++;
            e.erase(it);
        }
        return e[0];
    }
    int mx=0;
    fo(i,l,r-w){
        v[w]=i-l+1;
        mx=max(mx,dfs(w+1,l,r));
    }
    return mx;
}
map<vector<int>,int>mp;
void solve(){
    cin>>n;
    fo(i,1,n){
        cin>>a[i];
        p[i]={a[i],i};
        r[i]=rr[i]=n+1;
    }
    sort(p+1,p+n+1,greater<pii>());
    fo(i,1,n){
        int x=p[i].sc;
        s.insert(x);
        auto it=s.find(x);
        if (it!=s.begin()){
            l[x]=(*--it);
            if (it!=s.begin()){
                ll[x]=(*--it);
                it++;
            }
            it++;
        }
        if (++it!=s.end()){
            r[x]=(*it);
            if (++it!=s.end())
                rr[x]=(*it);
        }
    }
    fo(i,1,n){
        int lc=ll[i]+1,t=l[i],rc=r[i]-1;
        int l0=(t-lc+1)/2+((lc|t)&1^1);
        int l1=(t-lc+1)/2+(lc&t&1);
        int r0=(rc-i+1)/2+((i|rc)&1^1);
        int r1=(rc-i+1)/2+(i&rc&1);
        rs+=l0*r1*a[i]+l1*r0*a[i];
        lc=l[i]+1,t=r[i],rc=rr[i]-1;
        l0=(i-lc+1)/2+((lc|i)&1^1);
        l1=(i-lc+1)/2+(lc&i&1);
        r0=(rc-t+1)/2+((t|rc)&1^1);
        r1=(rc-t+1)/2+(t&rc&1);
        rs+=l0*r1*a[i]+l1*r0*a[i];
        lc=l[i]+1,rc=r[i]-1;
        l0=(i-lc+1)/2+((lc|i)&1^1);
        l1=(i-lc+1)/2+(lc&i&1);
        r0=(rc-i+1)/2+((i|rc)&1^1);
        r1=(rc-i+1)/2+(i&rc&1);
        rs+=l0*r0*a[i]+l1*r1*a[i];
    }
    fo(i,1,n)
        fo(j,i,min(i+5,n)){
            int s,mx=0,mx2=0;
            vector<int>va,vb;
            fo(t,i,j)
                vb.push_back(a[t]);
            sort(vb.begin(),vb.end());
            unique(vb.begin(),vb.end());
            fo(t,i,j)
                va.push_back(lower_bound(vb.begin(),vb.end(),a[t])-vb.begin()+1);
            if (!mp.count(va)){
                fo(t,i,j)
                    b[t]=a[t],a[t]=va[t-i];
                mp[va]=dfs(1,i,j);
                fo(t,i,j)
                    a[t]=b[t];
                s=vb[mp[va]-1];
            }
            else s=vb[mp[va]-1];
            fo(t,i,j){
                if (a[t]>=mx)
                    mx2=mx,mx=a[t];
                else if (a[t]>mx2)
                    mx2=a[t];
            }
            rs+=s,rs-=((j-i)&1)?mx2:mx;
        }
    cout<<rs<<'\n';
}
signed main(){
    Ios();
    int T=1;
    //cin>>T;
    while (T--)
        solve();
    return 0;
}
```
