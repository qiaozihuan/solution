也许不是很困难。

如果上来直接磕正解发现干不掉，不妨先考虑暴力怎么做。

容易看出，一个车站只乘一次车，可达的车站一定是一个区间。自然想到把第 $i$ 个车站乘一次车到达的区间 $[l_i,r_i]$ 求出来。

求这个区间是不难的。具体地，容易发现对于 $a_i<b_i$ 的线路，其相当于将 $r_{a_i},r_{a_{i+1}},\dots,r_{\min(b_i,a_{i+k-1})}$ 对 $b_i$ 取 $\max$；而 $a_i>b_i$ 的情况同理。直接对操作排序、序列并查集维护即可。

这样就有了一个暴力做法，每次操作直接令 $l'=r'=s$，暴力扩展 $l',r'$，如果 $t\in[l',r']$ 直接退出即可。暴力扩展即（同时）做以下操作：

- $l'\leftarrow\min\limits_{i=l'}^{r'}l_i$。
- $r'\leftarrow\max\limits_{i=l'}^{r'}r_i$。

这个暴力扩展还需要加一个 ST 表预处理。时间复杂度是 $\Theta(n^2)$ 的。

那这个是可以倍增优化的，总时间复杂度 $\Theta(n\log^2 n)$，结束了。具体可以参考代码实现。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define fr first
#define sc second
#define pii pair<int,int>
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
const int N=2e5+5;
int n,k,m,a[N],b[N],l[N],r[N],Q;
namespace ArrayDSU{
    int fa[N];
    vector<pair<int,pii> >el,er;
    int find(int x){
        if (fa[x]==x)
            return x;
        return fa[x]=find(fa[x]);
    }
    void merge(int x,int y){
        x=find(x),y=find(y);
        if (x!=y)
            fa[x]=y;
    }
    void init(){
        fo(i,1,n+1)
            fa[i]=i;
        sort(el.begin(),el.end());
        for (auto i:el){
            int v=i.fr,L=i.sc.fr,R=i.sc.sc;
            L=find(L);
            while (L<=R){
                l[L]=v;
                merge(L,L+1);
                L=find(L+1);
            }
        }
        fo(i,1,n+1)
            fa[i]=i;
        sort(er.begin(),er.end(),greater<pair<int,pii> >{});
        for (auto i:er){
            int v=i.fr,L=i.sc.fr,R=i.sc.sc;
            L=find(L);
            while (L<=R){
                r[L]=v;
                merge(L,L+1);
                L=find(L+1);
            }
        }
    }
}
using namespace ArrayDSU;
int tpl[N][21],tpr[N][21];
namespace ST{
    int lg[N];
    struct sttable{
        int fx[N][21],fn[N][21];
        void build(){
            fo(i,1,n){
                fx[i][0]=r[i];
                fn[i][0]=l[i];
            }
            fo(j,1,19)
                fo(i,1,n-(1ll<<j)+1){
                    fx[i][j]=max(fx[i][j-1],fx[i+(1<<j-1)][j-1]);
                    fn[i][j]=min(fn[i][j-1],fn[i+(1<<j-1)][j-1]);
                }
        }
        int qryl(int l,int r){
            int k=lg[r-l+1];
            return min(fn[l][k],fn[r-(1<<k)+1][k]);
        }
        int qryr(int l,int r){
            int k=lg[r-l+1];
            return max(fx[l][k],fx[r-(1<<k)+1][k]);
        }
    }st[21];
}
using namespace ST;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>k>>m;
    fo(i,1,m){
        cin>>a[i]>>b[i];
        if (a[i]<=b[i]){
            int L=a[i],R=min(b[i],a[i]+k-1);
            er.push_back({b[i],{L,R}});
        }
        else{
            int L=max(b[i],a[i]-k+1),R=a[i];
            el.push_back({b[i],{L,R}});
        }
    }
    fo(i,1,n){
        el.push_back({i,{i,i}});
        er.push_back({i,{i,i}});
    }
    init();
    lg[0]=-1;
    fo(i,1,n){
        lg[i]=lg[i>>1]+1;
        tpl[i][0]=l[i];
        tpr[i][0]=r[i];
    }
    st[0].build();
    fo(j,1,19){
        fo(i,1,n){
            int L=tpl[i][j-1],R=tpr[i][j-1];
            tpl[i][j]=st[j-1].qryl(L,R);
            tpr[i][j]=st[j-1].qryr(L,R);
        }
        fo(i,1,n){
            l[i]=tpl[i][j];
            r[i]=tpr[i][j];
        }
        st[j].build();
    }
    cin>>Q;
    while (Q--){
        int s,t,L,R,rs=0;
        cin>>s>>t;
        L=s,R=s;
        ro(j,19,0){
            int _L=st[j].qryl(L,R);
            int _R=st[j].qryr(L,R);
            if (_L>t||t>_R){
                rs+=(1<<j);
                L=_L,R=_R;
            }
        }
        if (rs==(1ll<<20)-1)
            cout<<"-1\n";
        else cout<<rs+1<<'\n';
    }
    return 0;
}
```
