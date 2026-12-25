### 思路

可以想到转移式子是 $dp[i]=\min_{0≤j<i}(dp[j]+(sc[i]-sc[j])×st[i]+(sc[n]-sc[j])×s)$，化简合并同类项得到 $dp[i]=\min_{0≤j<i}(-sc[j]×(st[i]+s)+dp[j]+sc[i]×st[i]+sc[n]×s)$，发现这个式子可以用李超线段树做。

考虑李超线段树，然后发现值域超了，因为 $sc[i]\in[-76800000,76900000]$，显然空间炸了，所以动态开点，代码如下：

```c++
#include<bits/stdc++.h>
#define int long long
#define rep(i,l,r) for(int i=l;i<=r;i++)
#define per(i,l,r) for(int i=l;i>=r;i--)
#define pb push_back
#define ull unsigned long long
using namespace std;
const int N=3e5+5;
const int L=8e7;
struct seg{
    int l,r;
}s[4*N];
struct node{
    int k,b;
}a[N];
int n,S;
int rt;
int cnt;
int num=-1;
int t[N];
int c[N];
int dp[N];
int root[4*N];
void add(int k,int b){
    a[++num]={k,b};
    return ;
}
int cal(int id,int pos){
    return a[id].k*pos+a[id].b;
}
void update(int &x,int l,int r,int u){
    if(!x){
        x=++cnt;
        root[x]=u;
        return ;
    }
    int &v=root[x];
    int mid=l+r>>1;
    if(cal(u,mid)<cal(v,mid))swap(u,v);
    if(cal(u,l)<cal(v,l))update(s[x].l,l,mid,u);
    if(cal(u,r)<cal(v,r))update(s[x].r,mid+1,r,u);
    return ;
}
int query(int x,int l,int r,int pos){
    if(!x)return 1e18;
    int mid=l+r>>1;
    int ans=cal(root[x],pos);
    if(pos<=mid)ans=min(ans,query(s[x].l,l,mid,pos));
    else ans=min(ans,query(s[x].r,mid+1,r,pos));
    return ans;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>S;
    rep(i,1,n){
        cin>>t[i]>>c[i];
        t[i]+=t[i-1];
        c[i]+=c[i-1];
    }
    add(0,0);
    update(rt,-L,L,num);
    rep(i,1,n){
        dp[i]=query(rt,-L,L,t[i]+S)+c[i]*t[i]+c[n]*S;
        add(-c[i],dp[i]);
        update(rt,-L,L,num);
    }
    cout<<dp[n];
    return 0;
}
```
