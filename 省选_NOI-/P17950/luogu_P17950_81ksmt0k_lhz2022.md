这题也太简单了。这能是模拟赛 T3？

首先有一个很显然的 $O(nq)$ 做法。一个区间 $[l,r]$ 是回文，说明 $S_l=S_r, S_{l+1}=S_{r-1} \dots$。直接用并查集合并这些相等的点。

两个字符串一定相等，当且仅当他们的长度一样，并且每一位所对应的并查集的根是相同的。

然后考虑直接优化这个东西。查询这个可以利用哈希简单维护，但是修改好像逃不掉。

然后你注意到，并查集的有效合并只有 $O(n)$ 次。每次合并好像也需要在很多个点更改哈希，但是只需要启发式合并一下，即可做到 $O(n\log n)$ 次更改哈希。

然后考虑优化一下**固定哈希中心，寻找一对对称的，值不同的地方**。

你可以直接维护一个正向和反向的哈希，直接二分回文半径，然后查询这两个哈希值是不是相等即可。

你发现线段树可以维护以上所有过程。

这题卡自然溢出哈希。


:::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define P 1145141
#define M 1000000009
#define N 100007
#define int long long

int pw[N];
int fa[N];
int n,q;
vector<int> g[N];

struct tree{
    int lans,rans,sz;
}tr[N<<2];
tree combine(tree lc,tree rc){
    tree res;
    res.lans=(lc.lans+rc.lans*pw[lc.sz])%M;
    res.rans=(rc.rans+lc.rans*pw[rc.sz])%M;
    res.sz=lc.sz+rc.sz;
    return res;
}
void pushup(int rt){
    tr[rt]=combine(tr[rt<<1],tr[rt<<1|1]);
}
void upd(int rt,int l,int r,int idx,int val){
    if(l==r){
        tr[rt].lans=tr[rt].rans=val;
        return;
    }
    int mid=(l+r)>>1;
    if(idx<=mid) upd(rt<<1,l,mid,idx,val);
    else upd(rt<<1|1,mid+1,r,idx,val);
    pushup(rt);
}
tree qry(int rt,int l,int r,int ql,int qr){
    if(ql<=l&&r<=qr){
        return tr[rt];
    }
    int mid=(l+r)>>1;
    if(qr<=mid) return qry(rt<<1,l,mid,ql,qr);
    else if(ql>mid) return qry(rt<<1|1,mid+1,r,ql,qr);
    else return combine(qry(rt<<1,l,mid,ql,qr),qry(rt<<1|1,mid+1,r,ql,qr));
}
void build(int rt,int l,int r){
    if(l==r){
        tr[rt]={l,l,1};
        return;
    }
    int mid=(l+r)>>1;
    build(rt<<1,l,mid);
    build(rt<<1|1,mid+1,r);
    pushup(rt);
}

int find(int x){
    return x==fa[x]?x:fa[x]=find(fa[x]);
}

void merge(int x,int y){
    x=find(x),y=find(y);
    if(x!=y){
        if(g[x].size()>g[y].size()){
            swap(x,y);
        }
        fa[x]=y;
        for(auto v:g[x]){
            upd(1,1,n,v,y);
            g[y].push_back(v);
        }
        g[x].clear();
    }
}

signed main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n>>q;
    pw[0]=1;
    for(int i=1;i<=n;++i){
        fa[i]=i;
        g[i].push_back(i);
        pw[i]=(pw[i-1]*P)%M;
    }
    build(1,1,n);
    while(q--){
        int op;
        cin>>op;
        if(op==2){
            int x,y,a,b;
            cin>>x>>y>>a>>b;
            if(y-x!=b-a){
                cout<<"Not equal\n";
                continue;
            }
            if(x>a){
                swap(x,a);
                swap(y,b);
            }
            int hshl=qry(1,1,n,x,y).lans;
            int hshr=qry(1,1,n,a,b).lans;
            // cout<<hshl<<' '<<hshr<<'\n';
            if(hshl==hshr){
                cout<<"Equal\n";
            }
            else{
                cout<<"Unknown\n";
            }
        }
        else{
            int l,r;
            cin>>l>>r;
            int len=r-l+1;
            int lmid=l+len/2-1;
            int rmid=r-len/2+1;
            int lst=1;
            while(1){
                int ll=lst,rr=len/2,ans=-1;
                while(ll<=rr){
                    int mid=(ll+rr)>>1;
                    // cout<<ll<<' '<<rr<<' '<<mid<<'\n';
                    auto uu=qry(1,1,n,lmid-mid+1,rmid+mid-1);
                    if(uu.lans!=uu.rans){
                        ans=mid;
                        rr=mid-1;
                    }
                    else{
                        ll=mid+1;
                    }
                }
                if(ans==-1){
                    break;
                }
                else{
                    int pl=lmid-ans+1,pr=rmid+ans-1;
                    // cout<<"merge "<<pl<<' '<<pr<<'\n';
                    merge(pl,pr);
                    lst=ans+1;
                }
            }
        }
    }
}
```
:::

时间复杂度 $O(n\log^2 n+q\log n)$。
