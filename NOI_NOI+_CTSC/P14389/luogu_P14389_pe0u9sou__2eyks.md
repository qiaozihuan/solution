做这个题一开始以为只能往一个方向走。先假设只能往一个方向走。

所以我想到一个假做法，维护 $lt_i$ 表示一直往左走能到达走廊 $(i,i+1)$ 的最右起点房间 $x$；而 $rt_i$ 则表示只往右走到走廊 $(i,i+1)$ 的最左起点房间。

不妨设起点 $x$ 在终点 $y$ 左边，只需要起点和终点之间走廊的 $lt_i\geq x$ 就可以了。$x$ 在右边同理。ST 表随便维护个最值做完了。

然而并不是这样，两个方向都可以走。

于是有一个暴力扩张的做法。记录 $l_i,r_i$ 表示 $i$ 为起点能走到的范围。

假设现在尝试从 $[L,R]$ 扩张到 $[L-1,R]$，判断一下 $rt_{L-1}\leq R$ 就可以了。往另一边扩张同理。

这样是 $\Theta(n^2)$ 的，过不了。

有一个优化，假设已经求完了 $[1,i-1]$ 能走到的范围，求 $i$ 的范围向左扩张到 $j$ 时，可以直接将 $[l_i,r_i]$ 与 $[l_j,r_j]$ 取并。

但这个只有往一边扩展的时候能优化。我们把扩张的顺序改成随机排列，就可以优化两边，过掉这个题了。

第 $i$ 次扩张的期望枚举次数为 $\frac{n}{i}$，总和是调和级数，故复杂度均摊为 $\Theta(n\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define fr first
#define sc second
#define pii pair<int,int>
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
const int N=5e5+5;
mt19937 rnd(time(0));
int n,q,a[N],lt[N],rt[N],l[N],r[N],p[N];
vector<int>e[N];
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n;
    fo(i,1,n-1)
        cin>>a[i];
    fo(i,1,n){
        int k,x;
        cin>>k;
        while (k--){
            cin>>x;
            e[x].push_back(i);
        }
    }
    fo(i,1,n-1){
        int t=lower_bound(e[a[i]].begin(),e[a[i]].end(),i+1)-e[a[i]].begin();
        lt[i]=(t?e[a[i]][t-1]:0);
        rt[i]=(t<e[a[i]].size()?e[a[i]][t]:n+1);
    }
    fo(i,1,n){
        l[i]=r[i]=i;
        p[i]=i;
    }
    shuffle(p+1,p+n+1,rnd);
    fo(j,1,n){
        int i=p[j];
        while (1){
            int sb=0;
            if (l[i]>1&&rt[l[i]-1]<=r[i])
                l[i]--,sb=1;
            if (r[i]<n&&lt[r[i]]>=l[i])
                r[i]++,sb=1;
            if (!sb)
                break;
            l[i]=min(l[i],l[l[i]]);
            r[i]=max(r[i],r[r[i]]);
        }
    }
    cin>>q;
    while (q--){
        int x,y;
        cin>>x>>y;
        cout<<(l[x]<=y&&y<=r[x]?"YES\n":"NO\n");
    }
    return 0;
}
```
