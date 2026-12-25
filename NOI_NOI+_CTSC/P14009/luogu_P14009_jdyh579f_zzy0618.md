式子简单用莫反推一下。

$$\sum^{a_l}_{b_1=1}\sum^{a_{l+1}}_{b_2=1}\sum^{a_{l+2}}_{b_3=1}\dots\sum^{a_{r}}_{b_{r-l+1}=1} [\gcd(b_1,b_2,b_3,\dots,b_{r-l+1})=1]$$

$$\sum^{a_l}_{b_1=1}\sum^{a_{l+1}}_{b_2=1}\sum^{a_{l+2}}_{b_3=1}\dots\sum^{a_{r}}_{b_{r-l+1}=1} \sum_{d|b_1,d|b_2,\dots,d|b_r-l+1}\mu(d)$$

$$\sum_d\mu(d)\sum^{a_l}_{b_1=1}\sum^{a_{l+1}}_{b_2=1}\sum^{a_{l+2}}_{b_3=1}\dots\sum^{a_{r}}_{b_{r-l+1}=1}[d|b1\land d|b2\land\dots\land d|b_{r-l+1}]$$

$$\sum_d\mu(d)\lfloor\frac{a_l}{d}\rfloor\lfloor\frac{a_{l+1}}{d}\rfloor\dots\lfloor\frac{a_r}{d}\rfloor$$

然后枚举 $d$，我们要求所有子区间的 $\prod \lfloor\frac{a_i}{d}\rfloor$。直接用线段树维护，对于每个节点，维护区间乘积，所有子区间的答案和，前缀的乘积和与后缀的乘积和。```push_up``` 的时候类似 cdq 一样计算一个过中点的贡献。

根据整除分块的原理，每个数只会有 $O(\sqrt n)$ 次变化（认为 $n$ 与 $a_i$ 同阶），所以直接暴力在线段树上修改就可以有 $O(n\sqrt n\log_2 n)$ 的做法。

问题是这样会被卡常，于是拜谢 gty 大佬的一个优化，若一个 $d$ 涉及的修改次数大于 $O(\frac{n}{\log_2 n})$ 级别直接暴力重构线段树，这样理论至少去掉一半的常数，实际更优。

```cpp
#include<bits/stdc++.h>
#define eb emplace_back
#define mid (l+r>>1)
#define F(i,a,b) for(int i=(a);i<=(b);++i)
#define D(i,a,b) for(int i=(a);i>=(b);--i)
using namespace std;
const int N=70005,M=4e7,P=998244353;
int n,a[N],mu[N],pr[N],vis[N],kkk;
int ls[N*2],rs[N*2],rt,tot;
int la[N*2],ra[N*2],s[N*2],t[N*2];
int ans;
vector<int> e[N];
void init(){
    const int n=70000;
    mu[1]=1;
    for(int i=2;i<=n;++i){
        if(!vis[i])pr[++kkk]=i,mu[i]=-1;
        for(int j=1;i*pr[j]<=n&&j<=kkk;++j){
            vis[i*pr[j]]=1;
            if(i%pr[j]==0)break;
			mu[i*pr[j]]=-mu[i];
        }
    }
}void pup(int p){
    s[p]=1ll*s[ls[p]]*s[rs[p]]%P;
    t[p]=(1ll*ra[ls[p]]*la[rs[p]]%P+t[ls[p]]+t[rs[p]])%P;
    la[p]=(1ll*s[ls[p]]*la[rs[p]]%P+la[ls[p]])%P;
    ra[p]=(1ll*s[rs[p]]*ra[ls[p]]%P+ra[rs[p]])%P;
}void bd(int &p,int l,int r){
    p=++tot;if(l==r)return;
    bd(ls[p],l,mid),bd(rs[p],mid+1,r);
}void rbd(int p,int l,int r,int x){
    if(l==r){s[p]=t[p]=la[p]=ra[p]=a[l]/x;return;}
    rbd(ls[p],l,mid,x),rbd(rs[p],mid+1,r,x);pup(p);
}void upd(int p,int l,int r,int x,int y){
    if(l==r){s[p]=t[p]=la[p]=ra[p]=y;return;}
    x<=mid?upd(ls[p],l,mid,x,y):upd(rs[p],mid+1,r,x,y);pup(p);
}signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;init();
    F(i,1,n){
        cin>>a[i];
        for(int l=1,r;l<=a[i];l=r+1)
            e[l].eb(i),r=a[i]/(a[i]/l);
        e[a[i]+1].eb(i);
    }bd(rt,1,n);
    F(x,1,70000){
        if(e[x].size()>4300)
            rbd(rt,1,n,x);
        else{
            for(int v:e[x])
                upd(rt,1,n,v,a[v]/x);
        }
        if(mu[x]>0)ans=(ans+t[rt])%P;
        if(mu[x]<0)ans=(ans+P-t[rt])%P;
    }if(ans<0)ans+=P;
    cout<<ans<<'\n';
    return 0;
}
```
