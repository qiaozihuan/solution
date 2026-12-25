题意很清晰明了，不多赘述。 

首先我们不考虑加入删除，先考虑给出的一段事件，如何计算出这段事件结束后的时间。                     

不难发现，每个事件对于答案的贡献是它的出现时间加上它后面事件进行时间的和。答案即为所有贡献取最大值。    

这个过程实际上相当于你从某个位置后开始一直进行事件没有停止。直观的算法是每到一个时间点把当前最远时间与其取最大值，和这个过程是等价的。     

可以发现这个东西可以用线段树进行两个区间的合并。节点上记录两个值 $B,S$ 分别表示该区间最远时间点和该区间 $d_i$ 的和。            
合并过程即为：$S_{p}=S_l+S_r,B_p=\max(S_r+B_l,B_r)$。                               

剩下不明白的看代码就完了。
```cpp
#include<bits/stdc++.h>
#define ll long long
#define pii pair<int,int>
#define e_b emplace_back
#define p_b push_back
#define fir first
#define sec second
#define gc getchar
#define ios ios::sync_with_stdio(0),cin.tie(0)
using namespace std;
const int N=1e6,mod=1e9+7,inf=1e9,M=3e5+5;
int T=1,q;
pii tk[M];
struct node{ll s,b;bool tg;}t[(N<<2)+5];
void pp(int p){t[p].s=t[p<<1].s+t[p<<1|1].s,t[p].b=max(t[p<<1].b+t[p<<1|1].s,t[p<<1|1].b);}
void pd(int p,int l,int r){
    if(t[p].tg){
        int mid=l+r>>1;
        t[p].tg=0;t[p<<1].tg=t[p<<1|1].tg=1;
        t[p<<1].s=t[p<<1|1].s=0,t[p<<1].b=mid,t[p<<1|1].b=r;
    }
}
void upd(int p,int l,int r,int x,int k,bool op){
    if(l==r){
        if(op)t[p].s=k,t[p].b=x+k;
        else t[p].s=0,t[p].b=r;
        return;
    }
    int mid=l+r>>1;pd(p,l,r);
    if(x<=mid)upd(p<<1,l,mid,x,k,op);
    else upd(p<<1|1,mid+1,r,x,k,op);
    pp(p);
}
node query(int p,int l,int r,int x,int y){
    if(x<=l&&r<=y)return t[p];
    int mid=l+r>>1;pd(p,l,r);
    node re,L,R;
    if(x<=mid)re=L=query(p<<1,l,mid,x,y);
    if(y>mid)re=R=query(p<<1|1,mid+1,r,x,y);
    if(x<=mid&&y>mid)re.s=L.s+R.s,re.b=max(L.b+R.s,R.b);
    return re;
}
void solve(){
    cin>>q;t[1].tg=1,t[1].s=0,t[1].b=N;
    for(int i=1;i<=q;i++){
        char c;int p,d;
        cin>>c;//cout<<c<<'\n';
        if(c=='+'){
            cin>>p>>d;
            tk[i]={p,d};
            upd(1,1,N,p,d,1);
        }else if(c=='-'){
            int k;cin>>k;
            tie(p,d)=tk[k];
            upd(1,1,N,p,d,0);
        }else cin>>p,cout<<query(1,1,N,1,p).b-1ll*p<<'\n';
    }
}
signed main(){
    ios;//cin>>T;
    while(T--)solve();
}
```
