只有颜色个数怎么做，拆贡献，然后转化成矩形面积并。

然后考虑第一问怎么做，直接对着一维扫描线，维护矩形并轮廓最下方，每次修改是一个区间推平，考虑颜色段均摊，每次只需要矩形加，加上第一次加的贡献，二维差分即可。

放一份代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=3005,mod=998244353,INF=2e9;
typedef unsigned long long ull;
typedef long long ll;
typedef pair<int,int> pii;
typedef pair<double,double> pdd;
#define qmi(a,b) a=min(a,b)
#define qma(a,b) a=max(a,b)
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define atrep(i,l,r) for(int i=(r);i>=(l);i--)
#define vec vector<int>
#define pb push_back
namespace fast_IO {
  //咕咕嘎嘎
} using namespace fast_IO;
const int M=1e5+5;
int n,m,k;
vector<pii>G[M];
int sum[N][N];
int a[N][N];
struct Node{
    int dx,dy,tx,ty;
};
struct node{
    int l;
    mutable int r;
    mutable int x;
    bool operator <(const node &x)const{
        return l<x.l;
    }
};
set<node>se;
auto split(int pos){
    auto it=se.lower_bound({pos,pos,0});
    if(it!=se.end()&&it->l==pos)  return it;  
    it--;
    int itl=it->l,itr=it->r,itval=it->x;
    it->r=pos-1;
    return se.insert({pos,itr,itval}).first;
}
void assign(int l,int r,int dx,int tx){//dy ty
    auto itr=split(r+1),itl=split(l);
    // cerr<<dx<<" "<<l<<" "<<tx<<" "<<r<<endl;
    for(auto it=itl;it!=itr;it++){
        int val=it->x;
        int up=max(it->x+1,dx);
        if(up<=tx){
            sum[up][it->l]++;
            sum[up][it->r+1]--;
            sum[tx+1][it->l]--;
            sum[tx+1][it->r+1]++;    
        }
    }
    se.erase(itl,itr);
    se.insert({l,r,tx});
}
int mp[M];
int main(){
    cin>>n>>m>>k;
    vector<int>Q;
    rep(i,1,n){
        rep(j,1,m){
            cin>>a[i][j];
            if(mp[a[i][j]]==0){
                mp[a[i][j]]=1;
                Q.push_back(a[i][j]);
            }
            G[a[i][j]].push_back({i,j});
        }
    }
    for(auto it:Q){
        int val=it;
        vector<Node>p;
        se.clear();
        se.insert({1,m,0});
        for(auto [i,j]:G[val]){
            int dx=max(i-k+1,1),dy=max(j-k+1,1);
            int tx=min(i,n-k+1),ty=min(j,m-k+1);
            // cout<<dx<<" "<<dy<<" "<<tx<<" "<<ty<<endl;
            p.push_back({dx,dy,tx,ty});
        }
        sort(p.begin(),p.end(),[&](Node x,Node y){
            if(x.tx!=y.tx) return x.tx<y.tx;
            return x.dx<y.dx;
        });
        for(auto [dx,dy,tx,ty]:p){
            assign(dy,ty,dx,tx);
        }
    }
    rep(i,1,n-k+1){
        rep(j,1,m-k+1){
            sum[i][j]+=sum[i-1][j];
        }
    }
    rep(i,1,n-k+1){
        rep(j,1,m-k+1){
            sum[i][j]+=sum[i][j-1];
        }
    }
    int maxn=0;
    ll res=0;
    rep(i,1,n-k+1){
        rep(j,1,m-k+1){
            maxn=max(maxn,sum[i][j]);
            res+=1ll*sum[i][j];
        }
    }
    cout<<maxn<<" "<<res<<endl;
}
```
