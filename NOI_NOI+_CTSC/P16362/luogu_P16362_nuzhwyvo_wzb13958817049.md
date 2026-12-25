$a+b \leq n$ 答案只可能是 $0,1,2$ 用 $f_i=a_i \ge a_{i-1}$ 的前缀和判断即可。

首先先判断可以在一步就可以的情况，那么剩下来的情况就不需要考虑重叠部分的顺序了，一定会在最后一次的时候排好，那么我们分为三个部分

$$
p=[1,n-y]  ,o=[n-y+1,x] , s=[x+1,n]
$$

那么就是应该将本该属于 $s$ 的数通过 $o$ 来传递过去。

>$l_o$ 为 $[1,n-y]$ 的数在 $o$ 的个数
>
>$l_s$ 为 $[1,n-y]$ 的数在 $s$ 的个数
>
>$r_o$ 为 $[x+1,n]$ 的数在 $o$ 的个数
>
>$r_p$ 为 $[x+1,n]$ 的数在 $p$ 的个数 

这个可以用主席树维护。

那么分为两种情况

- 先填充再流出
	- 不妨设我们先考虑将所有的 $[1,n-y]$ 的数放回到他本来的位置，则我们可以先将这些数从 $r$ 部分填充到 $o$ 部分，再转移到 $l$ 区域，那么每次可以转移 $len_o$ 个数向上取整再乘二次操作即可。
- 先流出再填充
	- 先将 $o$ 里面的元素转移出去再然后就变为了 $o$ 部分为空的先填充再流出。

代码如下

```cpp
//先填充再流出  
inline ll calc2(ll o,ll s,ll o_max){  
    if(s==0) return(o==0?0:2);  
    if(o<o_max){  
        ll w=min(o_max-o,s);  
        ll zw=s-w;  
        if(!zw) return 2;  
        return 2+2*((zw+o_max-1)/o_max);  
    }else return 2+2*((s+o_max-1)/o_max);  
}  
//先流出再填充  
inline ll calc1(ll o,ll s,ll o_max){  
    if(!o && !s) return 0;  
    if(o>0){  
        if(!s) return 1;  
        return 1+calc2(0,s,o_max);  
    }else return 1+calc2(0,s,o_max);  
}
```

则对于 $l$ 的数如果是先填充再流出，则对于 $r$ 的数就是先流出再填充，则需要对于这两者取较大值，反之同理。

```cpp
ll t1=calc1(l_o,l_s,x+y-n),t2=calc2(r_o,r_p,x+y-n);  
ll ans=max(t1,t2);  
t1=calc1(r_o,r_p,x+y-n),t2=calc2(l_o,l_s,x+y-n);  
ans=min(ans,max(t1,t2));  
cout<<max(2ll,ans)<<"\n";
```

因为前面已经判断过 $0,1$ 的情况，则这样的写法会出现本身 $l$ 或 $r$ 的数都出现在自己该出现的块中但是是乱序的则这样的情况需要左右各排序一次。

```cpp
#include<bits/stdc++.h>  
#define ll long long  
#define pii pair<ll,ll>  
using namespace std;  
const ll N=2e5+5,inf=1e17;  
ll n,q,a[N],rk[N],mx[20][N],mn[20][N],f[N],kk[N];  
pii get(int l,int r){  
    if(l>r) return {-1,inf};  
    ll t=__lg(r-l+1);  
    return {max(mx[t][l],mx[t][r-(1<<t)+1]),min(mn[t][l],mn[t][r-(1<<t)+1])};  
}  
struct edge{  
    ll x,y;  
    bool operator<(const edge&o)const{  
        if(x!=o.x) return x<o.x;  
        else return y<o.y;  
    }  
}b[N];  
#define ls(x) tree[x].lc  
#define rs(x) tree[x].rc  
ll cnt,root[N];  
struct node{  
    ll lc,rc,sum;  
}tree[N*20];  
inline void modify(ll &u,ll v,int l,int r,int p){  
    u=++cnt;tree[u]=tree[v];  
    if(l==r){  
        tree[u].sum++;  
        return ;  
    }  
    int mid=l+r>>1;  
    if(p<=mid) modify(ls(u),ls(v),l,mid,p);  
    else modify(rs(u),rs(v),mid+1,r,p);  
    tree[u].sum=tree[ls(u)].sum+tree[rs(u)].sum;  
}  
inline ll query(ll u,ll v,int l,int r,int ql,int qr){  
    if(ql>qr) return 0;  
    if(ql<=l && r<=qr) return tree[v].sum-tree[u].sum;  
    int mid=l+r>>1;  
    ll res=0;  
    if(ql<=mid) res+=query(ls(u),ls(v),l,mid,ql,qr);  
    if(qr>mid) res+=query(rs(u),rs(v),mid+1,r,ql,qr);  
    return res;  
}  
//先填充再流出  
inline ll calc2(ll o,ll s,ll o_max){  
    if(s==0) return(o==0?0:2);  
    if(o<o_max){  
        ll w=min(o_max-o,s);  
        ll zw=s-w;  
        if(!zw) return 2;  
        return 2+2*((zw+o_max-1)/o_max);  
    }else return 2+2*((s+o_max-1)/o_max);  
}  
//先流出再填充  
inline ll calc1(ll o,ll s,ll o_max){  
    if(!o && !s) return 0;  
    if(o>0){  
        if(!s) return 1;  
        return 1+calc2(0,s,o_max);  
    }else return 1+calc2(0,s,o_max);  
}  
inline bool check(){  
    for(int i=2;i<=n;i++) if(kk[i]<kk[i-1]) return 0;  
    return 1;  
}  
signed main(){  
    ios::sync_with_stdio(0),cout.tie(0),cin.tie(0);  
    freopen("sort.in","r",stdin);  
    freopen("sort.out","w",stdout);  
    cin>>n>>q;  
    for(int i=1;i<=n;i++) cin>>a[i],b[i]={a[i],i};  
    for(int i=2;i<=n;i++) if(a[i]>=a[i-1]) f[i]=1;  
    for(int i=1;i<=n;i++) f[i]+=f[i-1];  
    sort(b+1,b+1+n);  
    for(int i=1;i<=n;i++) rk[b[i].y]=i;  
    for(int i=1;i<=n;i++) mx[0][i]=mn[0][i]=rk[i];  
    for(int i=1;i<=n;i++) modify(root[i],root[i-1],1,n,rk[i]);  
    for(int i=1;i<=19;i++){  
        for(int j=1;j+(1<<i)-1<=n;j++){  
            mx[i][j]=max(mx[i-1][j],mx[i-1][j+(1<<i-1)]);  
            mn[i][j]=min(mn[i-1][j],mn[i-1][j+(1<<i-1)]);  
        }  
    }  
    while(q--){  
        ll x,y;cin>>x>>y;  
        if(f[n]==n-1){cout<<"0\n";continue;}  
        if(x==n || y==n){cout<<"1\n";continue;}  
        if(x+y<=n){  
            pii t1=get(1,x),t2=get(x+1,n-y),t3=get(n-y+1,n);  
            if((x+y<n && t1.first<=t2.second && t2.first<=t3.second && f[n-y]-f[x+1]==n-x-y-1) || (x+y==n && t1.first<=t3.second)){  
                ll ans=2;  
                if(f[x]==x-1) ans--;  
                if(f[n]-f[n-y+1]==y-1) ans--;  
                cout<<ans<<"\n";  
            }else cout<<-1<<"\n";  
        }else{  
            if(f[n-y]==n-y-1 && get(1,n-y).first==n-y && get(1,n-y).second==1){cout<<"1\n";continue;}  
            if(f[n]-f[x+1]==n-x-1 && get(x+1,n).first==n && get(x+1,n).second==x+1){cout<<"1\n";continue;}  
            //p=[1,n-y]  o=[n-y+1,x]  s=[x+1,n]  
            ll l_o=query(root[n-y],root[x],1,n,1,n-y);  
            ll l_s=query(root[x],root[n],1,n,1,n-y);  
            ll r_p=query(root[0],root[n-y],1,n,x+1,n);  
            ll r_o=query(root[n-y],root[x],1,n,x+1,n);  
            ll t1=calc1(l_o,l_s,x+y-n),t2=calc2(r_o,r_p,x+y-n);  
            ll ans=max(t1,t2);  
            t1=calc1(r_o,r_p,x+y-n),t2=calc2(l_o,l_s,x+y-n);  
            ans=min(ans,max(t1,t2));  
            cout<<max(2ll,ans)<<"\n";  
        }  
    }  
    return 0;  
}
```
