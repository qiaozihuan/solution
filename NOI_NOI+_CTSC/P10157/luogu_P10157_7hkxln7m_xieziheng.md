这是个只靠找规律的题解。

赛时 T2 做了有点久，这题没来得及把所有规律找完。

首先有一个可以轻松跑 $n\leq 100000$ 的爆搜方法，可以用来找规律。不过为了写出这个爆搜，可能要先写点更暴力的的找规。

以下记一个点的度数为父亲序列中其出现次数,记为 $d_i$。

首先显然所有的点的度数单调不增，且和为 $n-1$。这么直接爆搜应该就有 $15$ 分。注意到有度数的点只有 $\mathcal{O}(\log n)$ 个，可以设个界，记为 $m$。这样差不多可以跑 $n\leq 200$。

注意到 $n=2^k-1$ 时有序列恒为 $\frac n 2,\frac n 2 -2,1,1$ 可以获得 $15$ 分。

然后是一些常用剪枝，就是

- 搜的时候从大到小枚举，找到就不找了。

- 根据单调性、和为 $n-1$ 确定一下上下界。

再次注意到 $\frac n 2 \leq d+1 \leq \mathcal{O}(\frac n 2+\log n)$，可以粗略的把上界估计为 $\frac n 2 +3$，下界 $\frac n 2 -1$，然后 $\frac n 4 \leq d_2 \leq \frac n 2 -1$，且一般情况 $d_2 \geq 2^{k-1}-1$，$2^k<n$。

然后发现后面都形如 $2^k-1$。

这样就能跑 $n\leq 10^5$ 了。

然后需要一些比较困难的观察，就是发现 $d_1=\max_{k} {2\times k-\operatorname{popcount}(k)} <n$。然后后面的是 $n-k$ 的二进制拼凑，每一位还都减一。且 $d_2$ 把后面的 $d_3,\cdots,d_{n+1-2\times k+\operatorname{popcount}(k)}$ 都吃了。这是对的，就做完了。

```cpp

#include <bits/stdc++.h>
#define il inline
using namespace std;
typedef long long ll;
const ll mod=998244353;
il int pc(int x){
    int s=0;
    while(x) ++s,x-=(x&-x);
    return s;
}
il int len(int x){
    int s=0;
    while(x) ++s,x>>=1;
    return s;
}
il int ccc(int x){return (x&-x)==x;}
const int N=50,inf=1e9;
int T,n,m,k,a[N],s[N],ck,l[N],r[N],pw[N];ll ans;
void dfs(int x,int sum){
    if(ck) return ;
    if(x>m){
        int y=(n-m)&1;for(int i=1;i<=m;++i) y^=(a[i]+(i>1));
        if(!y){
            ck=1;for(int i=1;i<=m;++i) s[i]=a[i];
        }
        return ;
    }
    int v=min(r[x],min(a[x-1],n-1-sum)),u=max(l[x],(n-1-sum)/(m-x+1));
    if((m-x+1ll)*u+1ll*sum<n-1) ++u;
    if(x<3){
        for(int i=v;i>=u;--i)
            a[x]=i,dfs(x+1,sum+i),a[x]=0;
    }
    else{
        int vv=upper_bound(pw,pw+31,v)-pw-1,uu=lower_bound(pw,pw+31,u)-pw;
        for(int i=vv;i>=uu;--i) a[x]=pw[i],dfs(x+1,sum+pw[i]);
    }
}
il void init(){
    pw[0]=1;
    for(int i=1;i<31;++i) pw[i]=pw[i-1]*2;
    for(int i=0;i<31;++i) --pw[i];
}
il int calc(){
    int ret=a[1];
    for(int i=2;i<=m;++i) ret^=(a[i]+1);
    ret^=(n-m)&1;
    return ret;
}
il int get(int x,int k){
    vector<int> f;
    while(x) {
        f.push_back(x%10);
        x/=10;
    }
    reverse(f.begin(),f.end());
    return f[k-1];
}
int b[N],m1;
int x,y,z;
int main(){
    scanf("%d",&T);init();int tt;
    while(T--){
        ++tt;
        scanf("%d",&n),ans=0ll;if(n==2) {puts("2");continue;}if(n==3){puts("-1");continue;}
        if(ccc(n+1)){
            s[1]=(n>>1),s[2]=(n>>1)-2,s[3]=s[4]=1,x=2;
            for(int i=1;i<=4;++i)
                ans+=((2ll*x+s[i]-1ll)*s[i]/2ll)*i,x+=s[i];
            printf("%lld\n",ans%mod);continue;
        }
        k=n/2,m=1;while(2*(k+1)-pc(k+1)<n) ++k;
        a[1]=k;
        for(int i=30;i;--i) if((k>>i)&1) a[++m]=(1<<i)-1;
        x=2*k-pc(k);
        if(x<n-1) a[2]+=n-1-x;
        for(int i=3;i<=min(m,n-x+1);++i) {
            y=a[i],a[2]+=y,a[i]=0;
        }
        m1=0;
        for(int i=1;i<=m;++i) if(a[i]) b[++m1]=a[i];
        m=m1;for(int i=1;i<=m;++i) a[i]=b[i];
        x=2;
        for(int i=1;i<=m;++i) ans+=((2ll*x+a[i]-1ll)*a[i]/2ll)*i,x+=a[i];
        
        printf("%lld\n",ans%mod);if(calc()) puts("*");
    }
    return 0;
}
```
